# Comparador de Precios ML — Ariel Strumia

Herramienta interna de **Ariel Strumia** (Córdoba, Argentina) que consulta los precios publicados en **Mercado Libre Argentina** de los productos que la empresa tiene en stock. Sirve para comparar esos precios con los nuestros y tomar decisiones de precio de venta.

> ⚠️ Es una aplicación de **uso interno**. No se ofrece al público, no publica ni modifica publicaciones en Mercado Libre y no accede a datos personales de usuarios ni de compradores.

---

## ¿Qué hace?

1. **Toma el listado de productos en stock** desde el sistema de la empresa (código, descripción, marca y precio de venta actual).
2. **Busca cada producto en Mercado Libre** usando la API oficial, por descripción, marca o código.
3. **Junta los precios de las publicaciones que coinciden**: precio, condición (nuevo/usado), vendedor y envío.
4. **Arma una comparativa** con:
   - precio mínimo, máximo, promedio y mediana en ML;
   - la diferencia entre nuestro precio y el del mercado;
   - productos por encima o por debajo del rango de mercado.
5. **Exporta los resultados** a Excel/CSV para el análisis interno.

## Alcance y uso de la API

La aplicación **solo lee datos públicos**. Los recursos que usa son:

| Recurso | Uso |
|---|---|
| `POST /oauth/token` | Obtener y renovar el access token de la aplicación |
| `GET /sites/MLA/search` | Buscar publicaciones por palabra clave |
| `GET /items/{item_id}` | Consultar el detalle y el precio de una publicación |
| `GET /products/{product_id}` | Consultar productos de catálogo, cuando corresponda |
| `GET /categories/{category_id}` | Clasificar resultados por categoría |

- No crea, edita ni elimina publicaciones.
- No gestiona órdenes, preguntas ni mensajes.
- Respeta los límites de consultas de la API (las pide en tandas y con pausas entre ellas).
- Los tokens se guardan del lado del servidor y nunca quedan expuestos en el código ni en el repositorio.

## Arquitectura

```
Sistema de stock ──► Extracción de productos ──► Cliente API Mercado Libre
                                                        │
                                                        ▼
                    Reporte Excel / CSV ◄── Procesamiento y comparativa
```

## Configuración

Variables de entorno necesarias (archivo `.env`, no se sube al repositorio):

```env
ML_CLIENT_ID=tu_client_id
ML_CLIENT_SECRET=tu_client_secret
ML_REDIRECT_URI=https://tu-redirect-uri
```

## Estado del proyecto

🚧 En desarrollo:

- [x] Registro de la aplicación en Mercado Libre Developers
- [ ] Autenticación OAuth 2.0
- [ ] Búsqueda y obtención de precios
- [ ] Cruce con el listado de stock
- [ ] Reporte comparativo

## Contacto

**Ariel Strumia**
Desarrollo: María Constanza Strumia Carrara
📧 _tu-email@dominio.com_
📍 Córdoba, Argentina
