Architecture du projet
SkillTracker est structuré en deux volets principaux :

Backend (Node.js + Express + SQLite)
Le backend est responsable de la gestion des compétences, des objectifs et des quiz. Il utilise SQLite pour stocker les données.

Frontend (React + Vite)
Le frontend propose une interface utilisateur réactive permettant d'interagir avec le système de suivi des compétences. Il utilise des requêtes API pour communiquer avec le backend.


Tables principales
users : Contient les informations des utilisateurs (username, email, mot de passe).
skills : Liste des compétences des utilisateurs, leur niveau de progression et leur avancement.
goals : Contient les objectifs associés aux compétences.
quiz : Stocke les résultats des quiz passés par les utilisateurs.
quiz_questions : Les questions des quiz.
quiz_answers : Les réponses des utilisateurs aux questions.