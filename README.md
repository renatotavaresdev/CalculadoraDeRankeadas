# 🧮 Calculadora de Partidas Rankeadas

Projeto desenvolvido como parte do **Desafio DIO - Formação Lógica de Programação**.  
O objetivo é criar uma função capaz de calcular o **saldo de vitórias** de um jogador e determinar o **nível** em que ele se encontra com base em suas vitórias.

---

## 🎯 Objetivo

Criar uma função que:
- Receba como parâmetros a quantidade de **vitórias** e **derrotas** de um jogador;
- Calcule o **saldo de partidas ranqueadas**:  
  ```python
  saldo = vitorias - derrotas

| Vitórias     | Nível       |
| ------------ | ----------- |
| Menor que 10 | 🪨 Ferro    |
| 11 a 20      | 🥉 Bronze   |
| 21 a 50      | 🥈 Prata    |
| 51 a 80      | 🥇 Ouro     |
| 81 a 90      | 💎 Diamante |
| 91 a 100     | 🧙 Lendário |
| 101 ou mais  | 🔥 Imortal  |

🧠 Lógica do Programa

O código usa:

Variáveis → para armazenar vitórias e derrotas

Operadores aritméticos → para calcular o saldo

Estruturas de decisão (if / elif / else) → para classificar o nível

Função (def) → para organizar e reutilizar o código

Entrada de dados (input) → para interação com o usuário


def calcular_rank(vitorias, derrotas):
    saldo_vitorias = vitorias - derrotas

    if vitorias < 10:
        nivel = "Ferro"
    elif 10 <= vitorias <= 20:
        nivel = "Bronze"
    elif 21 <= vitorias <= 50:
        nivel = "Prata"
    elif 51 <= vitorias <= 80:
        nivel = "Ouro"
    elif 81 <= vitorias <= 90:
        nivel = "Diamante"
    elif 91 <= vitorias <= 100:
        nivel = "Lendário"
    else:
        nivel = "Imortal"

    return f"O Herói tem saldo de {saldo_vitorias} e está no nível de {nivel}."


def main():
    print("=== Calculadora de Partidas Rankeadas ===")
    vitorias = int(input("Digite a quantidade de vitórias: "))
    derrotas = int(input("Digite a quantidade de derrotas: "))

    resultado = calcular_rank(vitorias, derrotas)
    print(resultado)


if __name__ == "__main__":
    main()

