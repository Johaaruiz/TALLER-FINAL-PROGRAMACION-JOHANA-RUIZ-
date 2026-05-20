# TALLER-FINAL-PROGRAMACION-JOHANA-RUIZ-
Solución al problema 2 (Gestión de Menú y promociones para la evaluación final POA de la programación en Python UNAD. )


# ==========================================
# 1. DEFINICIÓN DE LA MATRIZ (MENÚ)
# ==========================================
# Estructura: [Nombre del Producto, Categoría, Precio Base]
menu = [
    ["Hamburguesa Clásica", "Comida", 12.50],
    ["Papas Fritas", "Acompañamiento", 4.00],
    ["Refresco de Cola", "Bebida", 2.50],
    ["Pizza Pepperoni", "Comida", 15.00],
    ["Tarta de Chocolate", "Postre", 6.00],
    ["Cerveza Artesanal", "Bebida", 5.50]
]

# ==========================================
# 2. MÓDULO / FUNCIÓN DE LÓGICA DE NEGOCIO
# ==========================================
def calcular_precio_final(producto, categoria_objetivo, umbral_precio):
    """
    Calcula el precio final de un producto aplicando un 15% de descuento
    si cumple con la categoría objetivo y supera el umbral de precio.
    """
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]
    
    # Verificar si cumple las dos condiciones de la promoción
    if categoria == categoria_objetivo and precio_base > umbral_precio:
        # Aplicar el 15% de descuento
        precio_final = precio_base * (1 - 0.15)
    else:
        # Mantener el precio base si no cumple las condiciones
        precio_final = precio_base
        
    return precio_final

# ==========================================
# 3. EJECUCIÓN Y SALIDA DE DATOS
# ==========================================

# Definimos los parámetros de la promoción para la prueba
CATEGORIA_PROMO = "Comida"
UMBRAL_PROMO = 10.00

print("-" * 65)
print(f"PROMOCIÓN: 15% desc. en '{CATEGORIA_PROMO}' con precio mayor a ${UMBRAL_PROMO:.2f}")
print("-" * 65)
print(f"{'Producto':<25} | {'Precio Base':<12} | {'Precio Final':<12}")
print("-" * 65)

# Recorrer la matriz y mostrar los resultados
for producto in menu:
    nombre_prod = producto[0]
    precio_b = producto[2]
    
    # Llamada al módulo para calcular el precio final
    precio_f = calcular_precio_final(producto, CATEGORIA_PROMO, UMBRAL_PROMO)
    
    # Formatear la salida en columnas organizadas
    print(f"{nombre_prod:<25} | ${precio_b:<11.2f} | ${precio_f:<11.2f}")

print("-" * 65)