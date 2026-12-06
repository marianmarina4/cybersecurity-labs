# 2FA Broken Logic

## Objetivo

Explotar fallo en la lógica de implementación de la autenticación de dos factores para acceder a la cuenta sin su código de verificación.

## Solución

1. Logueé con mi usuario `wiener`.\
   <img width="607" height="371" alt="image" src="https://github.com/user-attachments/assets/84fcfd45-8011-4f28-87d2-eb7512cb6af1" />


2. Capturé la petición de login de mi usuario y cambié el parametro `verify` para generar un código 2FA para el usuario víctima `carlos`.\
   <img width="601" height="258" alt="image" src="https://github.com/user-attachments/assets/e8227f04-447d-412a-ab17-e9decb11079e" />
   <img width="443" height="15" alt="image" src="https://github.com/user-attachments/assets/04066bf2-7669-431f-959b-5d7ea483d7b2" />


3. Volví a loguear con mi usuario e intercepté la petición de login del código 2FA.\
   <img width="606" height="365" alt="image" src="https://github.com/user-attachments/assets/17d45783-1acd-46e9-89b9-f847660e6c53" />


4. Envié la petición al Intruder y cambié el parámetro `verify` a `carlos` para realizar un ataque de fuerza bruta al código 2FA.\
   <img width="608" height="363" alt="image" src="https://github.com/user-attachments/assets/f9ca43b2-f0a6-49da-9071-00f1e6b60236" />


5. Realicé un ataque de fuerza bruta al código 2FA y encontré una combinación válida.\
   <img width="603" height="43" alt="image" src="https://github.com/user-attachments/assets/55890e1c-fc11-4bea-8426-e43578afe943" />


6. Logré loguearme con la cuenta víctima.\
    <img width="780" height="491" alt="image" src="https://github.com/user-attachments/assets/33f1ed1b-675d-431e-83c8-bd349be58aab" />




## Herramientas utilizadas
- Burp Suite
- Navegador Web
