El sistema permite calcular el Índice de Masa Corporal (IMC) de los usuarios y almacenar cada medición en una base de datos.

El flujo principal del sistema es:

1. El usuario se registra en la aplicación.
2. El usuario inicia sesión.
3. El sistema permite ingresar el peso del usuario.
4. El sistema calcula el IMC utilizando la fórmula:

IMC = peso / (estatura * estatura)

5. El sistema muestra la clasificación del IMC.
6. Cada medición se guarda en la base de datos.
7. El usuario puede consultar su historial de mediciones.

## Arquitectura

La aplicación utiliza el patrón MVC:

### Modelo
- Usuario
- MedicionIMC

### Controladores
- RegistroServlet
- LoginServlet
- IMCServlet
- HistorialRestServlet

### Vista
- registro.jsp
- login.jsp
- calcularIMC.jsp
- resultadoIMC.jsp
- historial.jsp

### Acceso a datos
- UsuarioDAO
- MedicionIMCDAO

## Base de datos

Base de datos: `imc_app`

Tablas:

- usuarios
- mediciones_imc!


<img width="303" height="560" alt="Captura de pantalla 2026-03-11 233208" src="https://github.com/user-attachments/assets/31fca141-c16b-4f87-a698-2252953abc97" />
<img width="326" height="525" alt="Captura de pantalla 2026-03-11 233216" src="https://github.com/user-attachments/assets/540f8cee-dca5-4bf9-899d-00a9dff95801" />

