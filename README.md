# Lin Family 西班牙之旅 2026–27

## 放上 GitHub Pages
1. 到 https://github.com/BethanyLin0/TravelPlans → Add file → Upload files，把 index.html 拖進去 → Commit changes。
2. Settings → Pages → Source 選 Deploy from a branch → Branch 選 main、資料夾選 /(root) → Save。
3. 網址：https://bethanylin0.github.io/TravelPlans/

## 讓大家的👍永久保存、全家人加總（Firebase，免費）
1. 到 https://console.firebase.google.com → Add project（可關閉 Google Analytics）。
2. Build → Firestore Database → Create database → 選 Production mode → 選離你最近的地區。
3. 進入 Rules 分頁，貼上以下內容後按 Publish：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /votes/{id} {
      allow read: if true;
      allow create, update: if true;
      allow delete: if false;
    }
  }
}
```

4. 專案設定（齒輪）→ General → Your apps → 按 </> 建立 Web app → 複製 `apiKey` 和 `projectId`。
5. 打開 index.html，找到最上面的 `const FB={apiKey:'YOUR_API_KEY',projectId:'YOUR_PROJECT_ID'};`，換成你的值，再上傳覆蓋 GitHub 上的 index.html。

完成後：第一次開網站會問名字，同一個名字在不同手機上算同一個人；票數存在 Firebase，關掉網站也不會消失，每 8 秒自動更新。
