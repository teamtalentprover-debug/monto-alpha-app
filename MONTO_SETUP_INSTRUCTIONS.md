# 🚀 Monto Alpha - Alag Repo Banane Ke Steps

## Step 1: GitHub Pe Naya Repo Banao
1. GitHub pe jao: https://github.com/new
2. Repository name: `monto-alpha-app`
3. Description: `Monto Alpha - Madhesh-focused EdTech Platform`
4. **Public** ya **Private** - jo chahiye select karo
5. **DO NOT** add README, .gitignore, or license
6. Click "Create repository"

## Step 2: Repo URL Copy Karo
GitHub new repo page pe ye command dikhega:
```
https://github.com/YOUR_USERNAME/monto-alpha-app.git
```
Ye URL copy kar lo.

## Step 3: Folder Copy Karo (Windows Explorer Mein)
1. Open: `C:\Users\Sachin\Desktop\Monto`
2. Copy the entire folder: `rbs-academy current`
3. Paste it in same location
4. Rename copied folder to: `monto-alpha-app`

## Step 4: Terminal Mein Commands Run Karo
Naye folder mein jao aur ye commands run karo:

```bash
cd "C:\Users\Sachin\Desktop\Monto\monto-alpha-app"

# Old Git history delete karo
rmdir /s /q .git

# Naya Git repo initialize karo
git init
git add .
git commit -m "Initial commit - Monto Alpha with Red & Gold theme"

# Apna GitHub repo URL yahan dalo (Step 2 se):
git remote add origin https://github.com/YOUR_USERNAME/monto-alpha-app.git

# Push karo
git branch -M main
git push -u origin main
```

## Step 5: Vercel Pe Deploy Karo

### Option A: Vercel CLI Se
```bash
cd "C:\Users\Sachin\Desktop\Monto\monto-alpha-app"
vercel login
vercel --prod
```

### Option B: Vercel Dashboard Se (Simpler)
1. Jao: https://vercel.com/new
2. "Import Git Repository" click karo
3. Select karo: `monto-alpha-app`
4. Click "Import"
5. Project settings:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
6. Click "Deploy"

## Step 6: APK Build (Optional)
Naye folder mein APK build karne ke liye:
```bash
cd "C:\Users\Sachin\Desktop\Monto\monto-alpha-app"
npm run build
npx cap sync android
cd android
.\gradlew.bat clean assembleDebug
```

---

## Important Notes:
- RBS Academy project (`rbs-academy current` folder) **bilkul safe** rahega
- Dono projects alag-alag GitHub repos honge
- Dono projects alag-alag Vercel URLs honge
- Monto Alpha ka code Red & Gold theme ke saath hoga

## Agar Problem Aaye:
- Git error: `.git` folder properly delete hua ya nahi check karo
- Vercel error: Vercel login check karo
- Build error: `node_modules` delete karke `npm install` phir se run karo

---

**Ready? Steps follow karo aur batao kahan problem aa rahi hai!** 🚀
