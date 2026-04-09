# tp7
<img width="1740" height="952" alt="0" src="https://github.com/user-attachments/assets/44a1ce06-78f0-48d4-a490-0d90ec2dc45f" />

<img width="1476" height="775" alt="1-1" src="https://github.com/user-attachments/assets/f471fa54-dc9c-4dc0-90ba-1e9e4072dbf7" />

<img width="1476" height="901" alt="1-2" src="https://github.com/user-attachments/assets/4166ada6-4d05-4261-86c7-8153386c6335" />

<img width="1901" height="880" alt="1-3" src="https://github.com/user-attachments/assets/c24e7ef6-c0bf-4efe-95f2-b057d772ec6e" />


Conclusion
L’environnement d’analyse dynamique de MobSF v4.5.0 a été correctement déployé sur WSL2 (Debian 12) avec Python 3.13.
Le serveur fonctionne sur http://0.0.0.0:8000, et l’API REST est opérationnelle.

L’émulateur Android a été lancé avec succès, le verity et l’AVB ont été désactivés, et le système de fichiers a été remonté en lecture/écriture, permettant une instrumentation complète.

L’interface Dynamic Analyzer pour l’application owasp.mstg.uncrackable3 est prête.
Les outils suivants sont disponibles :

Proxy HTTP(S) d’interception

Scripts Frida par défaut (dont bypass SSL pinning, root detection, debugger)

Scripts auxiliaires (trace de classes, méthodes, fichiers, etc.)

Injection / attachement via Spawn & Inject ou Attach

Exploration des activités et logs en temps réel

✅ L’environnement est entièrement prêt pour une analyse dynamique manuelle ou automatisée :
tests de sécurité côté client, contournement de protections, monitoring des appels système et réseau.
