# 📐 Exercício 02 — Cálculo de Retângulo

Programa de estrutura sequencial que lê as medidas de um retângulo e exibe sua **área**, **perímetro** e **diagonal**, com quatro casas decimais.

---

## 🧠 Conceitos Aplicados

- Estrutura sequencial
- Funções matemáticas: `Math.Sqrt` e `Math.Pow`
- Precedência de operadores e uso de parênteses
- Formatação de saída com casas decimais

---

## 📥 Entrada

| Variável | Descrição        |
|----------|------------------|
| `b`      | Base do retângulo   |
| `a`      | Altura do retângulo |

## 📤 Saída

| Campo      | Fórmula                                        |
|------------|------------------------------------------------|
| `area`     | `b * a`                                        |
| `perimetro`| `2 * (b + a)`                                  |
| `diagonal` | `Math.Sqrt(Math.Pow(b, 2.0) + Math.Pow(a, 2.0))` |

---

## 💡 Exemplo

**Entrada:**
```
5.0
4.0
```

**Saída:**
```
AREA = 20.0000
PERIMETRO = 18.0000
DIAGONAL = 6.4031
```

---

## 🛠️ Tecnologias

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

- **Linguagem:** C#
- **Plataforma:** .NET 10
- **Versionamento:** Git

---

## ▶️ Como Executar

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/seu-repositorio.git

# Acesse a pasta do exercício
cd Exercicio02

# Execute o projeto
dotnet run
```

---

## 📁 Estrutura do Projeto

```
Exercicio02/
├── Program.cs
├── Exercicio02.csproj
└── README.md
```
