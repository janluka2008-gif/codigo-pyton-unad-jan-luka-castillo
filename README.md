# codigo-pyton-unad-jan-luka-castillo
# =====================================================================
# FASE 5 - EVALUACIÓN FINAL POA
# Curso: Fundamentos de Programación (código 213022) - Universidad UNAD
# Problema 1: Nivel de compromiso de sesiones de clientes (matriz)
# Estudiante: [Escribir aquí su nombre completo]
# Grupo:      [Escribir aquí su grupo]
# =====================================================================

# Matriz (arreglo bidimensional): cada fila representa una sesión con el
# formato [ID del cliente, Duración de la sesión en segundos, Número de clics]
sesiones = [
    ["C001", 240, 12],   # Duración alta y muchos clics -> Alto
    ["C002", 45, 10],    # Duración menor a 60 segundos -> Bajo
    ["C003", 90, 5],     # No cumple Alto ni Bajo -> Medio
    ["C004", 300, 6],    # Duración alta pero clics no superan 8 -> Medio
    ["C005", 55, 2],     # Duración < 60 y clics < 3 -> Bajo
    ["C006", 200, 9],    # Duración > 180 y clics > 8 -> Alto
    ["C007", 70, 2],     # Clics menores a 3 -> Bajo
]


# ---------------------------------------------------------------------
# Función (módulo) que clasifica el compromiso de una sesión.
# Entrada: duración en segundos y cantidad de clics.
# Salida: nivel "Alto", "Medio" o "Bajo".
# ---------------------------------------------------------------------
def clasificar_compromiso(duracion, clics):
    # Alto: duración MAYOR que 180 segundos Y clics MAYORES que 8
    if duracion > 180 and clics > 8:
        return "Alto"
    # Bajo: duración MENOR que 60 segundos O clics MENORES que 3
    if duracion < 60 or clics < 3:
        return "Bajo"
    # Cualquier otra combinación se clasifica como Medio
    return "Medio"


# ---------------------------------------------------------------------
# Función que recorre la matriz con un ciclo repetitivo y construye
# el informe con el ID del cliente y su clasificación final.
# ---------------------------------------------------------------------
def generar_informe(matriz):
    # Arreglos para contar las sesiones por nivel de compromiso
    conteo = {"Alto": 0, "Medio": 0, "Bajo": 0}

    print("=" * 58)
    print("      INFORME DE COMPROMISO DE SESIONES - PLATAFORMA")
    print("=" * 58)
    print(f"{'ID Cliente':<12} {'Duración (s)':>13} {'Clics':>7} "
          f"{'Compromiso':>12}")
    print("-" * 58)

    # Estructura repetitiva que recorre cada fila de la matriz
    for fila in matriz:
        id_cliente = fila[0]
        duracion = fila[1]
        clics = fila[2]
        nivel = clasificar_compromiso(duracion, clics)
        conteo[nivel] += 1
        print(f"{id_cliente:<12} {duracion:>13} {clics:>7} "
              f"{nivel:>12}")

    print("-" * 58)
    print("Resumen del total de sesiones por nivel:")
    for nivel in ["Alto", "Medio", "Bajo"]:
        print(f"  Nivel {nivel:<6}: {conteo[nivel]} sesión(es)")
    print("=" * 58)


# ---------------------------------------------------------------------
# Función principal: punto de arranque del programa
# ---------------------------------------------------------------------
def main():
    print("SISTEMA DE EVALUACIÓN DE COMPROMISO DE CLIENTES - PROBLEMA 1")
    print("Fundamentos de Programación - Fase 5: Evaluación Final POA\n")
    generar_informe(sesiones)


# Ejecutar el programa principal
if __name__ == "__main__":
    main()

 
