# 🪪 Validador de CPF

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![Licença](https://img.shields.io/badge/licença-MIT-blue)

> 🔐 Valida CPFs com base no cálculo oficial dos dígitos verificadores — sem bibliotecas externas, puro Python.

---

## 🧮 Como funciona

O CPF tem 11 dígitos — os 9 primeiros são o número base, e os 2 últimos são os **dígitos verificadores**, calculados matematicamente. Este script recalcula esses dígitos e compara com o CPF informado.

**Exemplo:** `746.824.890-70`

### 🔢 Cálculo do 1º dígito
Multiplica os 9 primeiros dígitos por uma contagem regressiva de 10 até 2, soma tudo, multiplica por 10 e tira o resto da divisão por 11.

### 🔢 Cálculo do 2º dígito
Repete o processo com os 10 primeiros dígitos (incluindo o 1º dígito verificador), usando contagem regressiva de 11 até 2.

> ⚠️ Se o resultado for maior que 9, o dígito é `0`.

---

## ▶️ Como usar

```bash
python validador_cpf.py
```

```
CPF: [746.824.890-70]: 746.824.890-70
CPF 74682489070 é válido ✅
```

O script aceita CPF em qualquer formato — com pontos, traços, espaços ou só números.

---

## 🛡️ Validações

| Verificação | Resultado |
|---|---|
| CPF com dígitos corretos | ✅ Válido |
| Dígitos verificadores errados | ❌ Inválido |
| Sequências repetidas (`111.111.111-11`) | ❌ Rejeitado |
| Qualquer formatação de entrada | ✅ Aceito |

---

## 🗂️ Estrutura do cálculo

```
CPF:  7  4  6  8  2  4  8  9  0  -  7  0
     ×11 ×10 ×9 ×8 ×7 ×6 ×5 ×4 ×3    ×2
      77  40  54 64 14 24 40 36  0     14
                          soma = 363
                       363 × 10 = 3630
                      3630 % 11 = 0  → 2º dígito = 0 ✅
```

---

## ⚙️ Requisitos

- 🐍 Python 3.x
- 📦 Sem dependências externas (`re` e `sys` já vêm no Python)

---

## 📚 Autor

Desenvolvido como exercício da **aula 62** do curso **Python 101 - Udemy**.
