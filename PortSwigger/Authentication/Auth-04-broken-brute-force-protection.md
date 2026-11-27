# Broken brute-force protection, IP block

## Objetivo

Realizar un ataque de fuerza bruta sobre la contraseña del usuario víctima para acceder a su cuenta, evadiendo el bloqueo de IP.

## Solución

1. Intercepté la petición de login utilizando Burp Suite.\
   <img width="610" height="367" alt="image" src="https://github.com/user-attachments/assets/3084883b-47d4-4f9e-8458-93233d560de3" />


2. Creé una lista con el nombre de mi usuario `wiener` y el nombre de usuario víctima `carlos` intercalados entre sí e hice lo mismo con mi contraseña `peter` y las contraseñas candidatas.\
   <img width="113" height="527" alt="image" src="https://github.com/user-attachments/assets/d3f5ce85-bb3c-4279-9a5a-0d029ffe90f3" />


3. Utilicé Intruder para fuzzear ambas listas, evitando así el bloqueo de IP al loguearme con mi cuenta.\
   <img width="625" height="355" alt="image" src="https://github.com/user-attachments/assets/9e609777-a9db-45ec-b511-9886c179f5f9" />


4. Filtré el ataque según el estado de código y así encontré una contraseña válida.\
   <img width="813" height="57" alt="image" src="https://github.com/user-attachments/assets/12014986-fbea-4c47-aa7e-6041fb03648a" />


5. Identifiqué la contraseña correcta `11111111` a partir del ataque anterior.


6. Logré ingresar a la cuenta del usuario.\
    <img width="746" height="448" alt="image" src="https://github.com/user-attachments/assets/6d10cd47-4aba-49e1-9950-7bed4ded2c4e" />




## Herramientas utilizadas
- Burp Suite
- Navegador Web
