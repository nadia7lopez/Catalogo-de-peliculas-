# Catalogo-de-peliculas-
Catalogo de peliculas año, genero, duracion

peliculas = [
    {"título": "El viaje de chihiro", "director": "Hayao Miyazaki", "año": 2001, "género": "Anime", "duración": 125},
    {"título": "Tierra de osos", "director": "Aaron Blaise y Robert Walker", "año": 2003, "género": "Animación", "duración": 85},
    {"título": "Shrek", "director": "Andrew Adamson y Vicky Jenson.", "año": 2001, "género": "Animación 3D", "duración": 87},
    {"título": "Piratas del caribe: La venganza de Salazar", "director": "Joachim Rønning y Espen Sandberg", "año": 2017, "género": "Acción", "duración": 129},
    {"título": "Oppenheimer", "director": "Christopher Nolan", "año": 2023, "género": "Biografica", "duración": 180}
]

def filtrar_genero(peliculas, genero):
    return [p for p in peliculas if p["género"] == genero]

def filtrar_anio(peliculas, anio):
    return [p for p in peliculas if p["año"] > anio]

def ordenar_duracion(peliculas, descendente=False):
    return sorted(peliculas, key=lambda p: p["duración"], reverse=descendente)

# Filtrar por género
print("Películas de Animación:")
animacion = filtrar_genero(peliculas, "Animación")
for p in animacion:
    print(f"{p['título']} ({p['año']}) - {p['director']}")

# Filtrar por año (después de cierto año)
print("\nPelículas posteriores a 2010:")
recientes = filtrar_anio(peliculas, 2010)
for p in recientes:
    print(f"{p['título']} ({p['año']}) - {p['director']}")

# Ordenar por duración ascendente
print("\nOrdenadas por duración ascendente:")
ascendente = ordenar_duracion(peliculas, descendente=False)
for p in ascendente:
    print(f"{p['título']} ({p['año']}) - {p['duración']} min")

# Ordenar por duración descendente
print("\nOrdenadas por duración descendente:")
descendente = ordenar_duracion(peliculas, descendente=True)
for p in descendente:
    print(f"{p['título']} ({p['año']}) - {p['duración']} min")
