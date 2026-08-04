# minitalk - 42 | [FRENCH VERSION] _english below_

## 📚 Description

`minitalk` est un projet de l'école 42 qui permet de communiquer entre deux programmes via **signaux UNIX**.  
Le serveur reçoit les signaux et reconstruit le message, le client envoie les caractères bit par bit avec `SIGUSR1` (1) et `SIGUSR2` (0).  

---

## 🧠 Fonctionnement

* Le serveur affiche son PID
* Le client prend en argument le PID et le message
* Les signaux sont envoyés pour chaque bit
* Le serveur recompose le message et l’affiche
* En bonus, le serveur renvoie un signal au client pour confirmer la réception

---

## ⚙️ Compilation

| Commande      | Description                                 |
| ------------- | ------------------------------------------- |
| `make`        | Compile `client` et `server`                |
| `make clean`  | Supprime les fichiers objets (`.o`)         |
| `make fclean` | Supprime objets et exécutables              |
| `make re`     | Nettoie puis recompile entièrement          |

---

## 🖼️ Note du projet

<p align="center">
  <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/0f81d37f-0483-4001-948e-bc940ce6b006" />
</p>

---

## 🫐 Auteur

* Océane (ocviller)
* Piscine de Mars 2025
* Projet réalisé à 42 Paris, 2025

---

# minitalk - 42 | [ENGLISH VERSION]

## 📚 Description

`minitalk` is a project from the 42 curriculum that implements communication between two programs using **UNIX signals**.
The server receives signals and reconstructs the transmitted message, while the client sends each character bit by bit using `SIGUSR1` (1) and `SIGUSR2` (0).

---

## 🧠 How It Works

* The server displays its PID
* The client takes the server PID and a message as arguments
* Signals are sent for each bit of every character
* The server reconstructs and prints the received message
* Bonus: the server sends an acknowledgment signal back to the client to confirm that the message has been received

---

## ⚙️ Compilation

| Command       | Description                          |
| ------------- | ------------------------------------ |
| `make`        | Compiles `client` and `server`       |
| `make clean`  | Removes object files (`.o`)          |
| `make fclean` | Removes object files and executables |
| `make re`     | Cleans and recompiles the project    |

---

## 🖼️ Project Grade

<p align="center">
  <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/0f81d37f-0483-4001-948e-bc940ce6b006" />
</p>

---

## 🫐 Author

* Océane (ocviller)
* March 2025 Piscine
* Project completed at 42 Paris in 2025
