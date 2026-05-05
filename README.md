# LAB-12-Bypass-de-la-D-tection-de-Root-Android-avec-Medusa
Étape 1 — Préparer l’environnement Android et Frida
Cette étape consiste à préparer l’environnement Frida sur le PC et l’appareil Android. On installe Frida et on vérifie son bon fonctionnement avec ADB pour s’assurer que l’appareil est bien détecté. Ensuite, on lance frida-server sur l’appareil en choisissant la bonne version selon l’architecture CPU. Une fois le service actif, on vérifie la connexion avec frida-ps -Uai pour lister les applications. Si tout est correct, l’environnement est prêt pour l’instrumentation et l’analyse dynamique des apps Android.
<img width="1919" height="682" alt="image" src="https://github.com/user-attachments/assets/92faecb8-b07b-409f-8086-6bc6c6343191" />
<img width="1675" height="79" alt="image" src="https://github.com/user-attachments/assets/d1ba6137-25f3-4352-9fcf-0a3d2e340f3a" />

Étape 2 — Installer Medusa (outil d’instrumentation)
Cette étape consiste à cloner le dépôt Medusa depuis GitHub, puis à installer les dépendances Python nécessaires via requirements.txt. Ensuite, on lance le script principal pour vérifier que l’outil fonctionne correctement et qu’il peut interagir avec Frida pour l’analyse dynamique des applications Android.
<img width="1919" height="1072" alt="image" src="https://github.com/user-attachments/assets/455db43c-9b97-46c9-84cf-d15df6c75e1c" />

Étape 4 — Lancer l’app avec Medusa et activer le module de bypass root
Dans cette étape, l’outil Medusa est utilisé pour se connecter à un émulateur Android via ADB et Frida. L’application cible (DIVA) est détectée automatiquement et sélectionnée. Medusa analyse ensuite le système, liste les applications installées et prépare l’injection de scripts dans le processus de l’application. Cette phase permet d’activer des modules comme le bypass root ou SSL pinning afin de tester la sécurité de l’application en temps rée
<img width="1919" height="790" alt="image" src="https://github.com/user-attachments/assets/04668cd0-9475-4492-a97f-1e64f34612fe" />




