<div dir="rtl">

## סיכום המשימה – פריסת אפליקציית TaskFlow בשיטת GitOps
במשימה הזו הקמתי תהליך פריסה אוטומטי מלא לאפליקציית TaskFlow על גבי Kubernetes (Minikube) בעזרת Argo CD.

מה עשיתי בפועל:

1. התאמה ואריזה (Docker): ערכתי את ממשק האפליקציה (Frontend) כדי להתאים אותו לסביבה שלי, כתבתי Dockerfile ובניתי Image מקומי (taskflow:v1) ישירות לתוך סביבת המיניקיוב.
2. הגדרות Kubernetes: יצרתי תיקיית k8s עם קובץ deployment.yaml (להרצת האפליקציה במספר עותקים) וקובץ service.yaml מסוג NodePort לחשיפת האפליקציה.
3. ניהול קוד ב-Git: העליתי את כל הפרויקט וקובצי ההגדרות ל-Repository חדש ב-GitHub שישמש כמקור האמת (Source of Truth).
4. אוטומציה עם Argo CD: התקנתי את Argo CD על הקלאסטר וחיברתי אותו ל-Repository שלי עם סנכרון אוטומטי (Auto-Sync ו-Self-Heal).
5. בדיקה מקצה לקצה: וידאתי שהאפליקציה עולה ועובדת בדפדפן, ולאחר מכן ביצעתי שינוי בקובץ ה-Deployment ב-GitHub (הגדלת כמות ה-Replicas מ-2 ל-3) וראיתי את Argo CD מזהה את העדכון ומרים את ה-Pod הנוסף לבד.
 
קישור:
https://github.com/lotanbh/taskflow-gitops.git


## צילומי מסך

### 1. סטטוס הסנכרון ב-Argo CD
![Argo CD Status](screenshots/1-argocd-status.png)

### 2. האפליקציה רצה בדפדפן
![App in Browser](screenshots/2-app-browser.png)

### 3. בדיקת המשאבים ב-Kubernetes
![Kubernetes Pods](screenshots/3-kubectl-pods.png)

### 4. מבנה ה-Repository ב-GitHub
![GitHub Repository](screenshots/4-github-repo.png)


</div>
