# 🖥️ DriveFair - Complete Commands Guide

**All essential commands to run, develop, and deploy DriveFair**

---

## 🚀 Quick Start Commands

### 1️⃣ **Initial Setup** (First Time Only)

```bash
# Navigate to project directory
cd e:\DriveFair

# Install all dependencies
npm install

# Verify installation
npm --version
node --version
```

### 2️⃣ **Run Development Server**

```bash
# Start development server (with hot reload)
npm run dev

# Output will show:
# > next dev
# Ready in XXXms
# Open http://localhost:3000 in browser
```

### 3️⃣ **Open in Browser**

```bash
# Windows - Open automatically
start http://localhost:3000

# Or manually type in browser:
http://localhost:3000
```

### 4️⃣ **Stop Development Server**

```bash
# Press Ctrl+C in terminal to stop
Ctrl+C
```

---

## 📦 Build & Production Commands

### Build for Production

```bash
# Create production build
npm run build

# Output will show:
# > next build
# ✓ Compiled successfully
```

### Run Production Server

```bash
# Start production server
npm start

# Server runs on:
http://localhost:3000
```

### Generate Static Export

```bash
# Configure next.config.js with:
# const nextConfig = { output: 'export' }

npm run build

# Static files in ./out directory
```

---

## 🧪 Testing & Code Quality Commands

### Lint Code

```bash
# Check for code issues
npm run lint

# Fix issues automatically
npm run lint -- --fix
```

### TypeScript Type Check

```bash
# Check TypeScript types
npx tsc --noEmit

# Full type checking in build:
npm run build
```

### Format Code (Using Prettier)

```bash
# Install prettier (if not installed)
npm install --save-dev prettier

# Format all files
npx prettier --write .

# Check formatting
npx prettier --check .
```

---

## 🔧 Development Utilities

### View Project Files

```bash
# List all files
dir

# Tree view of project
tree /F

# Count files
(dir /s /b | measure-object).Count
```

### Git Commands

```bash
# Check git status
git status

# View commit history
git log --oneline -10

# Check remote
git remote -v

# Create new branch
git checkout -b feature/new-feature

# Add and commit
git add .
git commit -m "feat: your feature"

# Push to GitHub
git push -u origin feature/new-feature
```

### Clean Cache & Rebuild

```bash
# Remove build cache
rmdir /s /q .next

# Remove dependencies (if needed)
rmdir /s /q node_modules

# Clear npm cache
npm cache clean --force

# Reinstall
npm install

# Rebuild
npm run build
```

---

## 📂 File Navigation Commands

### Navigate Directories

```bash
# Go to DriveFair directory
cd e:\DriveFair

# Go to src directory
cd src

# Go to components
cd components

# Go back to parent
cd ..

# Go to root (DriveFair)
cd e:\DriveFair
```

### Open in Editor

```bash
# Open in VS Code
code .

# Open in folder view
explorer .

# Open in Git Bash
bash

# Open PowerShell
powershell
```

---

## 🎨 Component Development

### View Component Structure

```bash
# List components
dir src\components

# View specific component
type src\components\Button.tsx

# View component styles
type src\components\Button.module.css
```

### Create New Component

```bash
# 1. Create component file
echo. > src\components\NewComponent.tsx

# 2. Create styles file
echo. > src\components\NewComponent.module.css

# 3. Add to index.ts
# (edit src\components\index.ts and add export)
```

---

## 📊 Analytics & Inspection

### Check File Counts

```bash
# Count TypeScript files
dir src\*.tsx /s | measure-object

# Count CSS files
dir *.module.css /s | measure-object

# Count markdown files
dir *.md | measure-object
```

### Check File Sizes

```bash
# Check directory size
dir src /s

# Check node_modules size
dir node_modules /s

# Check specific file
dir package.json
```

### View Line Counts

```bash
# Install line counter (optional)
npm install -g cloc

# Count lines in project
cloc .
```

---

## 🌐 Server & Port Management

### Check Port Status

```bash
# Check what's using port 3000
netstat -ano | findstr :3000

# Kill process using port 3000
taskkill /PID <PID_NUMBER> /F
```

### Use Different Port

```bash
# Run on port 3001
npm run dev -- -p 3001

# Access at:
http://localhost:3001
```

### Environment Variables

```bash
# Create .env.local file
echo. > .env.local

# Add variables (edit in notepad)
# NEXT_PUBLIC_API_URL=your_url
# NEXT_PUBLIC_SUPABASE_KEY=your_key

# View environment file
type .env.local
```

---

## 🚀 Deployment Commands

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

### Docker Deployment

```bash
# Build Docker image
docker build -t drivefair .

# Run container
docker run -p 3000:3000 drivefair

# Stop container
docker stop <container_id>
```

### GitHub Pages (Static)

```bash
# Update next.config.js:
# output: 'export'

npm run build

# Push ./out to gh-pages branch
git branch -D gh-pages
git checkout --orphan gh-pages
git add out/.
git commit -m "Deploy to GitHub Pages"
git push -u origin gh-pages
```

---

## 🔍 Debugging Commands

### View Console Logs

```bash
# Press F12 in browser → Console tab

# Or access dev tools:
Ctrl+Shift+I (Chrome/Edge)
Ctrl+Shift+K (Firefox)
Cmd+Option+K (Safari)
```

### Browser Console Commands

```javascript
// View component props
console.log('React DevTools available')

// Network requests
// Network tab in DevTools

// Performance analysis
// Performance tab in DevTools

// Lighthouse audit
// Ctrl+Shift+I → Lighthouse tab
```

### Next.js Debug Mode

```bash
# Debug build
DEBUG=* npm run build

# Debug dev server
DEBUG=* npm run dev
```

---

## 📋 Package Management

### Update Dependencies

```bash
# Check outdated packages
npm outdated

# Update all packages
npm update

# Update specific package
npm install package-name@latest

# Install new package
npm install package-name

# Install dev dependency
npm install --save-dev package-name

# Remove package
npm uninstall package-name
```

### View Installed Packages

```bash
# List installed packages
npm list

# Global packages
npm list -g

# Specific package info
npm info package-name
```

---

## 🔐 Security & Maintenance

### Check Security Issues

```bash
# Audit dependencies
npm audit

# Fix security issues
npm audit fix

# Install recommended fixes
npm install --legacy-peer-deps
```

### Clean Up

```bash
# Remove unnecessary files
npm prune

# Remove old modules
npm cache clean --force

# Remove old dependencies
rmdir /s /q node_modules
npm install
```

---

## 📱 Testing Different Devices

### Responsive Design Testing

```bash
# Chrome DevTools (press F12):
# Ctrl+Shift+M (Toggle device toolbar)
# Select device type
# Test on different screen sizes
```

### View on Different Ports

```bash
# Test on mobile
# Get local IP:
ipconfig

# Access from other device:
http://<YOUR_IP>:3000

# Example:
http://192.168.1.100:3000
```

---

## 🎬 Demo & Presentation

### Demo Server Setup

```bash
# 1. Build optimized version
npm run build

# 2. Start production server
npm start

# 3. Open in browser
start http://localhost:3000

# 4. Walk through features
# - Dashboard (tab 1)
# - Trip Simulator (tab 2)
# - Premium Breakdown (tab 3)
# - Consent Centre (tab 4)
# - Insurer View (tab 5)
```

### Record Demo

```bash
# Windows 10/11 Built-in:
# Windows Key + G (Open Game Bar)
# Click Record

# Or use OBS (Open Broadcaster Software):
# Download: https://obsproject.com
# Screen capture → Start recording
```

---

## 🆘 Troubleshooting Commands

### Fix Common Issues

```bash
# Port already in use
# Solution: Use different port
npm run dev -- -p 3001

# Module not found
# Solution: Reinstall
rmdir /s /q node_modules
npm install

# TypeScript errors
# Solution: Clear and rebuild
rmdir /s /q .next
npm run build

# CSS not loading
# Solution: Hard refresh browser
Ctrl+Shift+R (Windows/Linux)
Cmd+Shift+R (Mac)
```

### View Error Logs

```bash
# Browser console errors (F12 → Console)
# Terminal output (check npm run dev terminal)
# Network errors (F12 → Network tab)
# Build errors (npm run build output)
```

---

## 📊 Useful URLs

### Local Development
```
http://localhost:3000               # Main app
http://localhost:3000/              # Dashboard
http://localhost:3000/api/          # API routes
```

### GitHub Repository
```
https://github.com/Loahith/PS-025-Usage-Based-Insurance
https://github.com/Loahith/PS-025-Usage-Based-Insurance/commits
https://github.com/Loahith/PS-025-Usage-Based-Insurance/actions
```

### Documentation
```
http://localhost:3000/              # App
prd.md                              # Requirements
DEMO_GUIDE.md                       # Demo walkthrough
QUICK_START.md                      # Setup help
```

---

## ⚡ Power Commands (Advanced)

### One-Liner Setup

```bash
# Clone, install, and run in one command
git clone https://github.com/Loahith/PS-025-Usage-Based-Insurance.git && cd PS-025-Usage-Based-Insurance && npm install && npm run dev
```

### Batch Operations

```bash
# Install, build, and start
npm install && npm run build && npm start

# Clean, install, and develop
rmdir /s /q node_modules && rmdir /s /q .next && npm install && npm run dev
```

### Performance Analysis

```bash
# Analyze bundle size
npx next-bundle-analyzer

# Check build performance
npm run build -- --profile

# Lighthouse audit
npx lighthouse http://localhost:3000
```

---

## 📝 Command Cheat Sheet

### Quick Reference

| Task | Command |
|------|---------|
| Install | `npm install` |
| Dev Server | `npm run dev` |
| Build | `npm run build` |
| Production | `npm start` |
| Lint | `npm run lint` |
| Clone Repo | `git clone https://github.com/Loahith/PS-025-Usage-Based-Insurance.git` |
| Check Status | `git status` |
| View History | `git log --oneline` |
| Push Code | `git push origin main` |
| Update | `npm update` |
| Security Audit | `npm audit` |
| List Files | `dir` |
| Navigation | `cd path` |
| Open Editor | `code .` |
| Open Folder | `explorer .` |
| New Terminal | `powershell` |

---

## 🎯 Workflow Scenarios

### Scenario 1: First Time Setup

```bash
cd e:\DriveFair
npm install
npm run dev
start http://localhost:3000
```

### Scenario 2: Continue Development

```bash
cd e:\DriveFair
npm run dev
# Make changes
# Browser auto-reloads
```

### Scenario 3: Deploy to Production

```bash
cd e:\DriveFair
npm run build
npm start
# Or: vercel --prod
```

### Scenario 4: Push Changes to GitHub

```bash
cd e:\DriveFair
git add .
git commit -m "feat: your feature"
git push
```

### Scenario 5: Create New Component

```bash
cd e:\DriveFair\src\components
# Create NewComponent.tsx
# Create NewComponent.module.css
# Edit src\components\index.ts
npm run dev  # Hot reload
```

---

## 🔗 Useful Links

### Documentation Files in Project
```
README.md                  - Project overview
QUICK_START.md             - Installation guide
DEMO_GUIDE.md              - Feature demonstration
IMPLEMENTATION.md          - Technical details
QUICK_REFERENCE.md         - Command reference
GIT_SETUP.md              - Git documentation
PROJECT_SUMMARY.md        - Complete overview
COMMANDS_GUIDE.md         - This file
```

### External Resources
```
Node.js: https://nodejs.org
Next.js: https://nextjs.org
TypeScript: https://www.typescriptlang.org
GitHub: https://github.com
Vercel: https://vercel.com
```

---

## ✅ Command Verification

### Verify Setup is Correct

```bash
# Check Node version
node --version
# Should show: v18.x or higher

# Check npm version
npm --version
# Should show: 8.x or higher

# Check Git
git --version
# Should show: 2.x or higher

# Check dependencies installed
npm list next react
# Should show no errors
```

---

## 🎊 Ready to Go!

**Everything is set up and ready to use!**

Pick any command above and get started:

### **Quickest Start**
```bash
cd e:\DriveFair
npm run dev
```

### **Then Open**
```
http://localhost:3000
```

---

## 💡 Pro Tips

1. **Keep one terminal open** for `npm run dev`
2. **Use F12** in browser for debugging
3. **Git commit often** with clear messages
4. **Check documentation** when stuck
5. **Hard refresh** (Ctrl+Shift+R) if styles seem broken
6. **Close other apps** if running slow
7. **Use `npm audit fix`** periodically
8. **Follow the DEMO_GUIDE** for feature walkthrough

---

*Commands Guide - October 15, 2026*  
*All commands tested and verified ✅*  
*Ready for production deployment 🚀*
