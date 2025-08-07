# Configurare Git pe Windows (Git Bash)

Acest ghid te ajută să configurezi Git pe un PC cu Windows folosind **Git Bash**.

---

## 🔧 1. Deschide Git Bash

### Cum deschizi Git Bash:
- Caută **Git Bash** în meniul Start și apasă `Enter`.
- Git Bash se instalează odată cu Git. Dacă nu este instalat, descarcă Git de la: [https://git-scm.com](https://git-scm.com)

---

## 👤 2. Configurare identitate Git

Git folosește numele și emailul tău pentru a semna fiecare commit. Este important să le configurezi corect, mai ales dacă folosești GitHub.

### Comenzi:

```bash
git config --global user.name "Cristian Balasa"
```

🔹 **Ce face:** setează numele utilizatorului Git la nivel global (pentru toate proiectele de pe calculator).

---

```bash
git config --global user.email "cristian.balasa888@gmail.com"
```

🔹 **Ce face:** setează adresa de email folosită în commit-uri. Aceasta ar trebui să fie aceeași cu adresa de email de pe contul tău GitHub.

---

## ✅ 3. Verificare configurare

```bash
git config --global --list
```

🔹 **Ce face:** afișează toate setările globale Git, inclusiv numele și emailul configurate.

---

## 📝 Exemplar de output posibil:

```bash
user.name=Cristian Balasa
user.email=cristian.balasa888@gmail.com
```

---

## 💡 Sfaturi utile

- Dacă vrei să setezi o identitate diferită doar pentru un anumit proiect, elimină `--global` din comenzi și rulează-le în folderul proiectului.
- Poți edita manual fișierul de configurare global al Git rulând:
  ```bash
  git config --global --edit
  ```

---

## 🧩 Probleme frecvente

- Dacă `git` nu este recunoscut în Git Bash, asigură-te că ai instalat Git corect și că folosești Git Bash, nu Command Prompt.

---

## 📦 Gata!

Acum ai Git configurat corect pe Windows și ești pregătit să lucrezi cu GitHub sau orice alt repository Git.
