# BancoInicial — Arquitectura Hexagonal (Laboratorio 07-B)

Sistema bancario de consola que evoluciona la versión en capas del Laboratorio 07-A
(etiqueta `lab-7a`) hacia una arquitectura hexagonal de **puertos y adaptadores**.
Conserva las cinco opciones: registrar cuenta, depositar, retirar, consultar saldo y salir.

## Autor
- Aderly Pizarro — trabajo individual.

## Estructura

```
pe.edu.unsch.banco
├── dominio/
│   └── CuentaBancaria.java                  reglas de la cuenta (núcleo)
├── aplicacion/
│   ├── puertos/
│   │   ├── CuentaUseCase.java               puerto de ENTRADA: operaciones que ofrece el sistema
│   │   └── MovimientoRepository.java        puerto de SALIDA: guardar(String movimiento)
│   └── CuentaService.java                   implementa CuentaUseCase
└── infraestructura/
    ├── entrada/
    │   └── Main.java                        adaptador de consola y punto de composición
    └── salida/
        ├── ArchivoMovimientoRepository.java adaptador: movimientos en movimientos.txt
        └── MemoriaMovimientoRepository.java adaptador: movimientos en una lista
```

## Puertos y adaptadores
- **Puerto de entrada `CuentaUseCase`:** lo implementa `CuentaService`. `Main` declara la
  variable con el tipo de la interfaz, así la consola solo conoce las operaciones del sistema.
- **Puerto de salida `MovimientoRepository`:** `CuentaService` depende de esta interfaz y la
  recibe por constructor; no sabe si los movimientos van a un archivo, a memoria o a una BD.
- **Adaptadores de salida:** `ArchivoMovimientoRepository` y `MemoriaMovimientoRepository`
  implementan el puerto de salida.
- **Composición:** `Main` es la única clase que conoce las implementaciones concretas. Para
  cambiar de adaptador se cambia una sola línea de `Main`; dominio y servicio no se modifican.

## Ejecución
- IntelliJ IDEA: ejecutar `pe.edu.unsch.banco.infraestructura.entrada.Main`.
- Terminal: `mvn compile exec:java`
- Cambiar de adaptador: en `Main`, comentar la línea "Prueba A" y descomentar "Prueba B".

## Pruebas
- `mvn clean test` ejecuta 11 pruebas JUnit.
- Los casos manuales P01–P08 están en `pruebas.md` (los del 07-A en `PRUEBAS_LAB7A.md`).

## Limitación conocida
La cuenta vive en memoria y no se restaura al reiniciar. Con el adaptador de memoria,
además, el historial de movimientos se pierde al cerrar el programa.
