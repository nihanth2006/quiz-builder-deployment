# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

# Quiz Builder – Fullstack Cloud-Native Deployment

## 📘 Project Overview
This project demonstrates deployment of a **Quiz Builder Fullstack Application** on **Kubernetes** using **Docker** and **Ansible** for automation and scalability.

---

## 🧩 Architecture
Frontend (React/Angular) → Backend (Node.js API) → Kubernetes Cluster

---

## 🐳 Dockerization
Build Docker images for both frontend and backend:
```bash
docker build -t your-dockerhub-username/quiz-frontend ./frontend
docker build -t your-dockerhub-username/quiz-backend ./backend


