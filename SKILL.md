---
name: "vault-click-login"
description: "보안 프로그램이 걸린 로그인 화면에서 Aside Vault 비밀번호를 넣는 공통 규칙. 칸 종류(일반 폼, 인증서 암호창, 키보드보안·가상키보드 칸, OS 전자서명 창)에 따라 autofillItem과 인라인 제안 클릭 중 하나를 고르고, 클릭 방식의 절차·항목 선택·금지 사항·막힐 때 넘기는 기준을 정함. 홈택스·위택스·4대보험 EDI·토탈서비스·위하고·은행·공공기관처럼 공동인증서, MagicLine, AnySign4PC, KSBiz, CrossEX, TouchEn, TransKey가 붙은 사이트의 로그인과, 'Vault로 채웠는데 창이 닫혀', '비밀번호가 들어갔는데 확인이 안 눌려', '자동완성이 안 먹어' 같은 증상에 사용. 사이트별 로그인 스킬이 있으면 그 스킬과 함께 읽음."
---

# 보안 입력창 로그인: Vault 값은 사람처럼 클릭으로

## 원칙

- 보안 프로그램은 칸에 적힌 값보다 실제 클릭·키 입력 이벤트를 봄. API로 넣은 값은 화면에 보여도 서명 요청이 나가지 않거나, 창이 저절로 닫히거나, 칸이 비어 있는 것으로 처리됨
- 판단 기준은 사이트가 아니라 값이 들어갈 칸의 주인. 일반 HTML 폼이면 API 입력 가능, 보안 프로그램이 그린 칸이면 클릭 입력만 가능
- 클릭 방식 = 칸 클릭 → Aside Vault 인라인 제안 표시 → 제안 항목 클릭. 사용자가 손으로 하는 동작과 같은 경로

## 1. 칸 종류별 방식

| 칸 종류 | 예 | 방식 |
|---|---|---|
| 일반 아이디·비밀번호 폼 | 위하고·위하고T 로그인, 홈택스 아이디 로그인, 홈택스 세무대리 관리번호 폼 | `passwordManager.autofillItem` 먼저. "No fillable fields"이거나 칸이 비면 클릭 방식으로 전환 |
| 인증서 암호창(브라우저 안 iframe·레이어) | 홈택스 MagicLine, 토탈서비스·건보 EDI AnySign4PC, 국민연금 EDI KSBiz | 클릭 방식만 |
| 키보드보안·가상키보드가 켜진 칸 | TouchEn·TransKey가 켜진 칸(`data-tk-kbdtype` 등) | 사이트 스킬의 보안 끄는 경로 먼저, 그다음 클릭 방식 |
| OS 창(브라우저 밖) | 위택스 CrossEX "전자 서명 작성" | Vault도 computer-use도 닿지 않음. 바로 `handOff` |

- `autofillItem`은 제출까지 함. 제출 후 `로그인` 버튼 재클릭 금지
- 한 번 `autofillItem`으로 성공한 사이트라도 다른 날 실패한 기록 있음(홈택스 아이디 로그인). 실패하면 같은 명령 반복 대신 클릭 방식으로 전환

## 2. 클릭 방식 절차

1. **탭을 앞으로:** `await page.bringToFront()`. 백그라운드 탭은 칸을 클릭해도 제안이 뜨지 않음. 여러 사이트를 병렬로 열었어도 비밀번호 단계는 한 탭씩
2. **칸 클릭과 제안 선택을 한 호출에서:** 제안창(`iframe [origin="Aside Vault"]` 안 dialog "Aside 인라인 제안")은 금방 사라져 다음 호출에선 ref가 무효가 되는 경우 있음. 칸을 클릭한 같은 호출에서 모든 프레임을 뒤져 버튼 클릭
3. **결과 확인:** 새 스냅샷으로 확인. 제안 선택만으로 창이 제출되는 사이트 있음(홈택스, 건보 EDI). `확인`을 누르기 전에 창이 아직 있는지 먼저 확인
4. **첫 선택에 칸이 비는 경우:** "인증서 암호를 입력…" 경고나 빈 칸이면 칸을 한 번 더 클릭하고 다시 선택. 흔한 현상(홈택스, 건보 EDI에서 반복 관찰). 2회까지

```js
// field: 최신 스냅샷의 암호 칸 locator. iframe 안 칸이면 frame.getByPlaceholder(...) 등
// itemName: 제안 버튼 이름의 일부. 버튼 이름 예 "저장된 로그인 정보 홈택스 인증서 로그인 채우기"
async function pickVaultSuggestion(page, field, itemName) {
  await page.bringToFront();
  for (let attempt = 1; attempt <= 2; attempt++) {
    await field.click();
    for (let t = 0; t < 10; t++) {
      for (const f of page.frames()) {
        const btn = f.getByRole('button', { name: itemName });
        if (await btn.count().catch(() => 0)) { await btn.first().click(); return attempt; }
      }
      await sleep(300);
    }
  }
  return 0; // 제안 없음: 4장으로
}
```

- 제안이 화면에는 보이는데 스냅샷·프레임 탐색에 안 잡히는 사이트 있음(국민연금 EDI). `page.screenshot()`으로 위치 확인 후 `page.mouse.click(x, y)`. 좌표 방식은 `visual-browse` 스킬 참고

## 3. 항목 고르기

- 제안 목록에는 현재 사이트 주소가 저장된 항목만 나옴. 웹사이트 주소가 없는 항목은 어느 사이트에서도 채워지지 않음
- 같은 계정이라도 주소가 다르면 안 나옴(wehago.com과 wehagot.com, 홈택스 인증서 항목과 다른 기관 인증서 항목)
- 제목이 `New Login`처럼 사이트명이 없을 수 있음. 헷갈리면 `passwordManager.listItems`로 제목·주소·사용자명만 확인(값 조회 금지)
- 한 사이트에 항목이 여러 개면 칸 용도에 맞춰 선택. 예: 홈택스는 인증서 암호창에 `인증서 로그인`, 관리번호 폼에 `관리번호 로그인`, 아이디 폼에 `아이디 로그인`
- 다른 사이트용 항목이 목록에 섞여 있으면 고르지 않음

## 4. 금지

- 보안 프로그램 칸에 `fillItemField`, `locator.fill`/`type`, `evaluate`로 value 넣기. 클릭 방식이 막혔을 때 우회 수단으로도 금지
- 제안창을 닫으려고 `Escape` 누르기(인증서 창까지 닫힘)
- 비밀번호 값 읽기(`inputValue`, `evaluate`). 채워졌는지는 스냅샷의 칸 표시와 경고 문구로만 판단
- 채팅으로 비밀번호 묻기
- 인증서 비밀번호 오류 후 재시도. 1회에서 중단(반복 오류 시 인증서 잠김)

## 5. 막힐 때

| 증상 | 조치 |
|---|---|
| 칸을 두 번 클릭해도 제안 없음 | 탭이 앞에 있는지, 다른 탭의 대기 중인 서명 창이 없는지 확인 후 1회 재시도. 그래도 없으면 `handOff` |
| 제안은 뜨는데 이 사이트 항목이 없음 | 사용자에게 Vault 항목에 사이트 주소 추가 요청 |
| 저장 항목 자체가 없음 | `handOff(page, { reason })`로 탭을 넘기고 턴 종료 |
| 채웠는데 창이 닫히고 로그인 안 됨 | 클릭 방식이 맞는지 확인. 맞으면 사이트 스킬의 실패 진단표로 |
| OS 전자서명 창 | `handOff`. 그 창이 열려 있는 동안 같은 보안 서비스를 쓰는 다른 사이트(예: 위택스 창 대기 중 국민연금 EDI 인증서 목록)가 멈출 수 있음 |

- 사용자가 응답할 수 없는 실행(예약 작업, 하위 에이전트)이면 `handOff` 대신 중단하고 멈춘 단계 보고

## 사이트별 스킬

| 사이트 | 스킬 | 이 규칙 밖의 특이점 |
|---|---|---|
| 홈택스 | `hometax-login` | MagicLine iframe, 제안 선택만으로 제출되기도 함 |
| 위하고·위하고T | `wehago-login` | 일반 폼이라 `autofillItem`. 2단계 인증 코드는 메일에서 |
| 고용·산재 토탈서비스 | `comwel-total-login` | 사업장 경로, 은행 인증서 기본 선택 주의 |
| 건강보험 EDI | `nhis-edi-login` | 키보드보안 끄는 직접 호출로 창을 연 뒤 클릭 방식 |
| 국민연금 EDI | `nps-edi-login` | 제안이 스냅샷에 안 잡혀 좌표 클릭 |
| 위택스 | 없음 | OS 전자서명 창이라 `handOff` |
