# Brute-forcing a stay-logged-in cookie

## Objetivo

Conseguir acceso a la cuenta de otro usuario explotando una cookie de sesión persistente.

## Solución

1. Capturé la petición de login al loguear con mi usuario `wiener` y marcar la opción `stay logged in`.\
   <img width="622" height="377" alt="image" src="https://github.com/user-attachments/assets/f2d9a208-a8de-4cf6-ae18-7f0e63b9987b" />
   <img width="858" height="293" alt="image" src="https://github.com/user-attachments/assets/bb1ec758-49a1-43f3-8a60-1ca64b097d9f" />


2. Decodifique la cookie `stay-logged-in` que está en base64 y crackie el hash MD5. Comprobé que esta formada por `base64(usuario+':'+md5HashContraseña)`\
   <img width="402" height="197" alt="image" src="https://github.com/user-attachments/assets/74d9588c-7611-4c2d-b716-221a14eb6524" />
   <img width="848" height="53" alt="image" src="https://github.com/user-attachments/assets/27f38dcf-5bb8-43b4-a646-d44728c2c40c" />


3. Envié la petición de la cookie al Intruder. Cambié el `id` por el de la víctima y fuzee el parámetro `stay-logged-in` con la lista candidata de contraseñas siguiendo una serie de reglas.\
   <img width="862" height="281" alt="image" src="https://github.com/user-attachments/assets/fb183e26-9fe0-4c92-9c59-41b87846b5bb" />
   <img width="440" height="217" alt="image" src="https://github.com/user-attachments/assets/1300e73e-e21c-434b-8d3b-b49dce03916e" />


4. Realicé un `Sniper Attack` y obtuve la cookie del usuario víctima.\
   <img width="1108" height="42" alt="image" src="https://github.com/user-attachments/assets/b963185d-6e2d-4d64-b7ea-95fa5ba08186" />


5. Logueé con la cuenta víctima utilizando su cookie.\
   <img width="352" height="385" alt="image" src="https://github.com/user-attachments/assets/85cdc972-093f-48be-945b-2545f5ee2d52" />





## Herramientas utilizadas
- Burp Suite
- Navegador Web
