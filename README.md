# Validador de tripulaciones

Herramienta web que cruza la asistencia de salida a ruta con la base de personal del León (BD Villavicencio) para:

- Calcular la antigüedad de cada conductor, RR y auxiliar a la fecha de corte.
- Validar la experiencia del conductor según la **matriz de criticidad de rutas** (julio 2026, 830 rutas), cruzada por el destino de la asistencia:
  - **Crítica alta** (Villanueva, Paratebueno, Guayabetal, El Dorado, El Japón): más de 12 meses.
  - **Crítica media** (los demás destinos evaluados): 6 meses o más.
  - Destinos que no están en la matriz: se les exige el mínimo de crítica media y se marcan como "Sin evaluar".
- Alertar cuando alguien no está en la base, va en un rol distinto a su cargo, figura retirado o aparece en varios vehículos el mismo día.
- Verificar el RR con el celular registrado en la asistencia.
- **Guardar cada día cómo salieron las tripulaciones** en un repositorio de GitHub y consultar el historial por día o por persona.

## Uso diario

1. Abre la página publicada en GitHub Pages.
2. Carga el Excel de asistencia del día. La BD del León solo se carga la primera vez o cuando se actualiza: queda guardada en ese navegador.
3. La criticidad sale sola de la matriz. Si cambia la matriz, cárgala en "Matriz de rutas"; si un destino hoy aplica otro nivel, tócalo para cambiarlo.
4. Revisa las rutas en rojo y confirma las coincidencias dudosas.
5. En **Historial de salidas**, pulsa **Guardar salida del día**.

Los archivos Excel se leen solo en el navegador; no se suben a ningún servidor.

## Dónde se guarda el historial

El historial va en un repositorio **privado** aparte (`validador-tripulaciones-datos`), en un CSV por mes:

```
registro/2026-12.csv
```

Una fila por tripulante y ruta: fecha, DT, vehículo, subdestino, ruta crítica, estado, rol, nombre, nombre en León, cédula, cargo, fecha de ingreso, meses, antigüedad y alertas. No se guardan celular, tipo de sangre ni EPS. Si se guarda dos veces el mismo día, la segunda reemplaza a la primera.

## Token de GitHub (una sola vez por navegador)

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Repository access: **Only select repositories** → `validador-tripulaciones-datos`.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Pega el token en la página, en "Token de GitHub", junto con `usuario/validador-tripulaciones-datos`, y pulsa **Conectar**.

El token queda guardado solo en ese navegador. No lo compartas ni lo pongas en el código.
