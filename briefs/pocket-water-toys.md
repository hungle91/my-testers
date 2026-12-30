# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 50 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Mở lần đầu: hướng dẫn 4 bước trên Ring Toss, hiểu được và bỏ qua được.
2. Ring Toss: giữ bơm trái, bơm phải, bơm tới hết hơi rồi nhả. Vòng phản ứng với nước, không bị kẹt hay bay ra ngoài bể.
3. Water Hoops: vào được từ kệ, bơm được, bóng phản ứng.
4. Đổ lại rồi hoàn tác trong 5 giây; thoát app giữa ván rồi mở lại: vào thẳng ván đang dở.
5. Cài đặt, bể hằng ngày, thử thách, vỏ và nền bị khoá: điều kiện mở rõ ràng.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`

## About this app
- What it does: Đồ chơi nước cầm tay kiểu thập niên 90: bấm bơm cho vòng rơi vào cọc, bóng vào rổ. Không đồng hồ, không thua.
- Flows to test: hướng dẫn; Ring Toss; Water Hoops; bể hằng ngày; thử thách; cài đặt.
- Expected behaviour (not bugs): Để giữ nút bơm, dùng `adb shell input swipe X Y X Y 1500` (cùng một điểm, giữ 1,5 giây). Bơm hết hơi phải nhả mới hồi, đúng thiết kế. Không cần thắng ván, và không đánh giá độ mượt vì đây là máy ảo.
- Do not: mua gói Pro hay thanh toán, bấm vào quảng cáo, đăng nhập tài khoản Google, gửi tin nhắn hay chia sẻ thật.
- Write all report text in Vietnamese. Keep JSON keys and severity values
  (blocker, major, minor, cosmetic) in English.
