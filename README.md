En la carpeta raiz siempre debemos encender el backend
docker compose up -d (Levanta postgre en segundo plano)
En la carpeta backend debes correr el springboot
.\mvnw spring-boot:run (Si no funciona solo dale al boton de run en VS code)
Y por ultimo correr el front en la  carpeta frontend
npm run dev
http://localhost:5173/

Al terminar el trabajo 
En las terminales de spring y react preciona control + c
por ultimo en la carpeta raiz pega este compando 
docker compose stop
