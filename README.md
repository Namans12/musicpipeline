# 🚀 Setup Guide (Move & Rebuild Project)

Follow these steps when moving the project to a new machine or directory.

---

## 1. Copy Only the Source Files

Exclude generated folders like `node_modules`, `dist`, and `.git`.

```powershell
robocopy "C:\Users\naman\Desktop\Music Pipeline\to-do" "D:\musicpipeline" /E /XD node_modules dist .git
```

```bash
robocopy "C:\Users\naman\Desktop\Music Pipeline\to-do" "D:\new-location" ^
  /E /XD node_modules dist .git
```

## 2. Navigate to the New Location

```powershell
cd "D:\new-location"
```

## 3. Install Dependencies

Installs all required packages (including native modules for this system).

```bash
npm install
```

## 4. Rebuild Native Modules (Electron Compatibility)

Ensures native modules match the local Electron version.

```bash
npm run rebuild
```

## 5. Build the Project (TypeScript → dist/)

```bash
npm run build
```

## 6. Run Tests

```bash
npx vitest run
```

## 7. Start the Application

```bash
npx start
```

---

## APIs to use - 

1. AcoustId - https://acoustid.org/api-key
2. Spotify Web API - https://developer.spotify.com/dashboard
**Create App** to get **Client ID & Client Secret**
3. Genuis API - https://genius.com/developers
**Create an API Client** to get **Client ID & Client Secret**
