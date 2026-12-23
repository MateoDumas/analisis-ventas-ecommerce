# Análisis de ventas de un e-commerce

Análisis de seis meses de ventas de una tienda ficticia de tecnología, cruzadas con su inversión en marketing. Es el proyecto final del curso **Data Analytics con Python** de Talento Tech (Buenos Aires, 2026).

**Resultado principal:** 2 de los 10 productos, Laptop y Smartphone, concentran el 67% de la facturación.

![Ventas por categoría](imagenes/ventas_por_categoria.png)

## Qué hice

1. **Limpieza:** de 520 registros eliminé 20 duplicados. Completé los precios vacíos con la media de cada producto y las categorías vacías con la más frecuente.
2. **Integración:** uní las ventas con la inversión en marketing por mes.
3. **Análisis:** estadística descriptiva, agrupaciones y correlaciones.
4. **Visualización:** gráficos con Matplotlib y Seaborn, y un panel interactivo con Plotly.

## Qué encontré

- **Electrónica** genera el 78,7% de la facturación, **Periféricos** el 16,7% y **Accesorios** el 4,5%.
- **No hay una tendencia sostenida:** el mes más alto fue abril ($170.877) y el más bajo, marzo ($118.043).
- **El precio casi no se relaciona con la cantidad vendida** (correlación de 0,04).

![Ventas mensuales](imagenes/ventas_mensuales.png)

## Limitaciones

- Los datos son sintéticos y cubren solo seis meses.
- El ROI del notebook compara todas las ventas del mes con la inversión en marketing. No descuenta costos ni separa las ventas que vinieron de las campañas, así que no mide el retorno real.

## Cómo ejecutarlo

```bash
pip install pandas numpy matplotlib seaborn plotly nbformat jupyter
jupyter notebook TPI_Data_Analytics_Dumas_Mateo.ipynb
```

GitHub puede no mostrar el panel de Plotly. Para verlo, hay que ejecutar el notebook.

## Archivos

| Archivo | Contenido |
|---|---|
| [`TPI_Data_Analytics_Dumas_Mateo.ipynb`](TPI_Data_Analytics_Dumas_Mateo.ipynb) | Análisis completo |
| `datos_ventas_originales.csv` | Ventas sin limpiar (520 registros) |
| `datos_marketing_originales.csv` | Inversión en marketing por mes y canal (30 registros) |
| `datos_ventas_limpios.csv` | Ventas después de la limpieza (500 registros) |
| `datos_consolidados_finales.csv` | Ventas por mes, categoría y producto, con la inversión del mes |

## Autor

Mateo Dumas · [LinkedIn](https://www.linkedin.com/in/mateo-dumas/)
