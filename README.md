# line-app
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>イベント管理（LIFF対応）</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    h2 { margin-top: 30px; }
    .tab-buttons button {
      padding: 10px 20px;
      margin-right: 5px;
      cursor: pointer;
      background: #ddd;
      border: none;
    }
    .tab-buttons button.active {
      background: #00C300;  /* LINEカラー */
      color: #fff;
    }
    .tab-content {
      display: none;
      margin-top: 20px;
      border: 1px solid #ccc;
      padding: 20px;
      border-radius: 5px;
    }
    .tab-content.active { display: block; }
    label { display: block; margin-top: 10px; }
    input, textarea, select {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
    }
  </style>
</head>
<body>

<h1>イベント管理（LIFF対応）</h1>

<!-- LIFFログイン情報表示 -->
<div id="userInfoBox" style="background:#f0f0f0; padding:10px; border-radius:5px; margin-bottom:20px;">
  <p>ユーザー情報：未ログイン</p>
</div>

<!-- タブ切り替え -->
<div class="tab-buttons">
  <button class="active" onclick="showTab('create')">イベントを作成</button>
  <button onclick="showTab('join')">イベントを探す</button>
</div>

<!-- ===================== -->
<!-- イベント作成 -->
<!-- ===================== -->
<div id="create" class="tab-content active">
  <h2>イベント作成</h2>

  <form id="createEventForm">
    <label>イベント名</label>
    <input type="text" name="title" required>

	<h3>日時</h3>

	<label>開始</label>
	<div style="display:flex; gap:10px;">
  <input type="date" name="startDate" required>
  <input type="time" name="startTime" required>
	</div>

	<label>終了</label>
	<div style="display:flex; gap:10px;">
  <input type="date" name="endDate" required>
  <input type="time" name="endTime" required>
	</div>

    <label>場所</label>
    <input type="text" name="location" required>

    <label>概要</label>
    <textarea name="description" rows="5" required></textarea>

    <button type="submit" style="margin-top:20px;">イベントを作成</button>
  </form>
</div>

<!-- ===================== -->
<!-- イベント検索・参加 -->
<!-- ===================== -->
<div id="join" class="tab-content">
  <h2>イベントを探す</h2>

  <label>キーワード検索</label>
  <input type="text" id="searchKeyword" placeholder="イベント名など">

  <button onclick="searchEvents()" style="margin-top:10px;">検索</button>

  <h3>検索結果</h3>
  <div id="searchResults">
    <p>検索結果がここに表示されます。</p>
  </div>
</div>

<!-- ===================== -->
<!-- JavaScript部分 -->
<!-- ===================== -->
<script src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>

<script>
// ---------------------------
// タブ切り替え
// ---------------------------
function showTab(tab) {
  document.querySelectorAll(".tab-content").forEach(el => el.classList.remove("active"));
  document.querySelectorAll(".tab-buttons button").forEach(el => el.classList.remove("active"));
  document.getElementById(tab).classList.add("active");
  event.target.classList.add("active");
}

// ---------------------------
// LIFF初期化（後でLIFF IDを追加）
// ---------------------------
async function initLiff() {
  try {
    await liff.init({
      liffId: "YOUR-LIFF-ID-HERE"  // ←後で入れるだけ！
    });

    // 自動ログイン
    if (!liff.isLoggedIn()) {
      liff.login();
    } else {
      getUserProfile();
    }
  } catch (err) {
    console.error("LIFFエラー:", err);
  }
}

// ---------------------------
// ユーザー情報取得
// ---------------------------
async function getUserProfile() {
  const profile = await liff.getProfile();
  document.getElementById("userInfoBox").innerHTML = `
    <p>こんにちは、<strong>${profile.displayName}</strong> さん</p>
    <img src="${profile.pictureUrl}" alt="profile" width="60" style="border-radius:50%;">
  `;
}

// ---------------------------
// ダミー検索
// ---------------------------
function searchEvents() {
  const keyword = document.getElementById("searchKeyword").value;

  document.getElementById("searchResults").innerHTML = `
    <p>「${keyword}」の検索結果：</p>
    <div style="border:1px solid #ccc; padding:10px; margin-top:10px;">
      <h4>サンプルイベント</h4>
      <p>日付：2025/01/01</p>
      <p>場所：東京</p>
      <button onclick="joinEvent()">参加申請する</button>
    </div>
  `;
}

function joinEvent() {
  alert("参加申請を送りました！");
}

// ---------------------------
// LIFF開始
// ---------------------------
initLiff();
</script>

</body>
</html>
