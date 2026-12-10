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

- **Desde GitHub Pages:** en Firebase (Cloud Firestore), colección `salidas`, un documento por día (`AAAA-MM-DD`) con una fila por tripulante. La configuración va en `FIREBASE_CONFIG` dentro de `index.html`.
- **Desde la página de Claude:** en el almacenamiento propio de esa página.

Se guarda ruta, rol, nombre, cargo, ingreso, antigüedad, estado y alertas. No se guardan cédula, celular, tipo de sangre ni EPS. Si se guarda dos veces el mismo día, la segunda reemplaza a la primera.

Reglas de Firestore que usa la página:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /salidas/{dia} {
      allow read, write: if true;
    }
  }
}
``` 
