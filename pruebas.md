# Pruebas — Laboratorio 07-B (Arquitectura Hexagonal)

Las pruebas del Laboratorio 07-A se conservan en `PRUEBAS_LAB7A.md`.

## Casos manuales (ejecución de Main por consola)

| ID | Entrada | Resultado esperado | Resultado obtenido | Estado |
|----|---------|--------------------|--------------------|--------|
| P01 | Registrar a Ana con S/ 1000 | Cuenta registrada, saldo 1000 | `Cuenta registrada \| Titular: Ana \| Saldo: S/ 1000.00` | Aprobada |
| P02 | Depositar S/ 500 | Saldo 1500 | `Deposito exitoso \| Saldo: S/ 1500.00` | Aprobada |
| P03 | Retirar S/ 200 | Saldo 1300 | `Retiro exitoso \| Saldo: S/ 1300.00` | Aprobada |
| P04 | Retirar S/ 2000 | Operación rechazada; saldo 1300 | `Operacion rechazada: Fondos insuficientes`; consulta: `Saldo: S/ 1300.00` | Aprobada |
| P05 | Depositar S/ -10 | Operación rechazada | `Operacion rechazada: El monto debe ser mayor que cero` | Aprobada |
| P06 | Adaptador TXT (Prueba A) con P01–P03 | El movimiento se agrega al archivo | `movimientos.txt` con 3 líneas (creación, depósito, retiro) | Aprobada |
| P07 | Adaptador memoria (Prueba B) con P01–P03 | El movimiento se agrega a la lista | Al salir se listan los 3 movimientos de la lista; no se crea `movimientos.txt` | Aprobada |
| P08 | Cambiar TXT ↔ memoria | Sin cambios en dominio ni servicio | Solo cambia la línea de `Main` que crea el repositorio (`git diff` muestra únicamente `Main.java`) | Aprobada |

Las operaciones rechazadas (P04 y P05) no generan movimientos en ningún adaptador.

## Prueba A — ArchivoMovimientoRepository

```
<fecha y hora> | Cuenta creada | Titular: Ana | Saldo inicial: S/ 1000.00
<fecha y hora> | Titular: Ana | Deposito: S/ 500.00 | Saldo actual: S/ 1500.00
<fecha y hora> | Titular: Ana | Retiro: S/ 200.00 | Saldo actual: S/ 1300.00
```

## Prueba B — MemoriaMovimientoRepository

```
Movimientos guardados en memoria (se pierden al cerrar):
  Cuenta creada | Titular: Ana | Saldo inicial: S/ 1000.00
  Titular: Ana | Deposito: S/ 500.00 | Saldo actual: S/ 1500.00
  Titular: Ana | Retiro: S/ 200.00 | Saldo actual: S/ 1300.00
```

Al cerrar el programa la lista (`ArrayList`) se pierde: el historial en memoria no es persistente.

## Pruebas automatizadas (JUnit 5)
`mvn clean test` → 11 pruebas, todas aprobadas.

| Clase | Pruebas | Qué verifica |
|-------|---------|--------------|
| `CuentaBancariaTest` | 5 | reglas del dominio (depósito, retiro, fondos insuficientes, monto negativo, decimales) |
| `CuentaServiceTest` | 4 | casos de uso a través del puerto `CuentaUseCase` con un repositorio falso |
| `MemoriaMovimientoRepositoryTest` | 2 | el adaptador de memoria guarda en la lista y devuelve una copia no modificable |
