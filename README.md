# atividade Problema: Controle de potência e velocidade de aspirador inteligente usando perceptron.
Entradas: Piso (1=carpete, 2=cerâmica, 3=madeira), Poeira (0–9), Obstáculos (0–5).
Saídas: Potência (1–3), Velocidade (1–5).
Função de ativação escolhida: Sigmoide (valores contínuos, permite escalonamento para várias classes).
Execução:

pip install scikit-learn matplotlib numpy
python aspirador.py


O script treina o perceptron, exibe previsões, gera gráfico de erro e permite testar novas entradas.
