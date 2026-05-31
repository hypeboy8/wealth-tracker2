# 로컬에서 작업 폴더 생성
mkdir wealth-tracker
cd wealth-tracker

# Git 초기화
git init
git remote add origin https://github.com/hypeboy8/wealth-tracker.git

# index.html 파일 저장
# (위의 HTML 코드를 index.html로 저장)

git add index.html
git commit -m "Initial commit: Wealth Tracker app"
git branch -M main
git push -u origin main
