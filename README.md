# Motor de compras de materias primas (escenario ficticio)

Motor de cálculo de un agente de IA que apoya al comprador de materias primas de una planta de productos de arcilla y EPS. Proyecto académico. **Todos los datos de `data/escenario_ficticio/` son inventados** y no describen ninguna empresa, planta, proveedor ni precio real.

El agente de IA lee las instrucciones de su configuración y usa este repositorio para calcular: el motor recalcula mínimos y máximos, detecta alzas sostenidas de demanda, califica proveedores y estima ahorros; el verificador revisa que cada cifra del informe del agente exista en `result.json`.

```bash
python make_demo_data.py
python comprador_mp.py --datos data/escenario_ficticio --salida outputs
python -m unittest discover -s tests -v
python verificar_informe.py --informe informe.txt --resultado outputs/result.json
```

Requiere Python 3.10 o superior con NumPy y pandas. Las plantillas de `plantillas/` muestran las columnas de cada archivo de entrada.
