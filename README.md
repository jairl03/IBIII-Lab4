# IBIII-Lab4-Filtro activo pasa‑bajos Sallen-Key: respuesta en frecuencia para el filtrado de bioseñales
En la presente experiencia se obtuvo, mediante simulación en LTspice, la respuesta en frecuencia de un filtro activo pasa-bajos Sallen-Key de segundo orden y ganancia unitaria, con el fin de determinar su frecuencia de corte. El circuito se armó con el amplificador operacional UniversalOpAmp2 alimentado con ±12 V, R1 = R2 = 18 kΩ, C1 = 220 nF y C2 = 100 nF, por lo que teóricamente se obtuvo f0 = 59.61 Hz, Q = 0.742 y fc = 62.39 Hz. La ganancia se midió en once frecuencias entre 10 Hz y 1 kHz con análisis transitorio, aplicando una senoidal de 1 Vpp y evaluando los valores pico a pico de V(in) y V(out) en los últimos cinco periodos mediante directivas .meas, y luego se contrastó con un análisis AC de 1 Hz a 10 kHz. De esta manera, la frecuencia de corte medida por interpolación logarítmica fue de 61.66 Hz, con un error de 1.17 % respecto al valor teórico, la pendiente entre 500 Hz y 1000 Hz fue de -40.02 dB/década y la diferencia máxima entre ambos análisis fue de 0.011 dB. Con estos valores, el filtro resulta adecuado como pasa-bajos para un monitor de ECG (-0.56 dB a 40 Hz), pero no para un ECG diagnóstico (-16.05 dB a 150 Hz) ni para EMG de superficie (-36.93 dB a 500 Hz).

# Integrantes
- Tito Fernandez, Dante Adrian           23190133
- Lázaro Canales, Jair Renato            23190377
- Arroyo Ramos, Rosbeth Nayelhy          23190114
- Sotomayor Villanueva Genny Solangch    23190393
