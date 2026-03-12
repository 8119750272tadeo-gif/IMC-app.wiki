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
<img width="1365" height="723" alt="Captura de pantalla 2026-03-11 195453" src="https://github.com/user-attachments/assets/0e4fe94e-e9aa-42d2-abe3-57a1844c126d" />
<img width="1362" height="728" alt="Captura de pantalla 2026-03-11 200840" src="https://github.com/user-attachments/assets/f8978a0a-0143-4ee3-8aab-9b1b91b547d4" />
<img width="1360" height="728" alt="Captura de pantalla 2026-03-11 200952" src="https://github.com/user-attachments/assets/d4322529-e4d4-4e01-bca6-c317b8b90b89" />
<img width="1361" height="681" alt="Captura de pantalla 2026-03-12 002805" src="https://github.com/user-attachments/assets/a47056f2-fecd-4356-9373-5a9f82447e74" />

