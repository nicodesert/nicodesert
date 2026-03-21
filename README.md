[README (3).md](https://github.com/user-attachments/files/26153345/README.3.md)
<div align="center">

# Olá, eu sou o Nicolas! 👋

### Estudante de Análise e Desenvolvimento de Sistemas
#### Apaixonado por transformar problemas reais em código limpo e funcional

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/nicolas-pinheiro-menezes)
[![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nicolaspinheiro26@outlook.com)
[![São Paulo](https://img.shields.io/badge/São_Paulo,_SP-🇧🇷-green?style=for-the-badge)](#)

</div>

---

## 👨‍💻 Sobre mim

```python
nicolas = {
    "nome":       "Nicolas Pinheiro Menezes",
    "localização": "São Paulo, SP 🇧🇷",
    "formação":   "ADS – Cruzeiro do Sul (3º semestre)",
    "buscando":   "Estágio em Desenvolvimento de Sistemas",
    "foco":       ["Web Development", "Python", "Back-end"],
    "aprendendo": ["Node.js", "SQL avançado", "APIs REST"],
}
```

- 🎓 Cursando **Análise e Desenvolvimento de Sistemas** na Universidade Cruzeiro do Sul
- 💼 Em busca de **oportunidade de estágio** na área de TI
- 🛠️ Gosto de construir projetos do zero — do back-end à interface
- 🌱 Sempre estudando algo novo
- 📫 Contato: **nicolaspinheiro26@outlook.com**

---

## 🚀 Tecnologias & Ferramentas

<div align="center">

### Linguagens
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Banco de Dados & Ferramentas
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

</div>

---

## 📂 Projetos em Destaque

### 🧠 Rede Neural MLP em C Puro — Classificação de Padrões
> Implementação completa de uma rede neural do zero, sem nenhuma biblioteca externa

**Tecnologias:** C (C99) · Backpropagation · Matemática Computacional · Machine Learning

Este projeto implementa um **Perceptron Multicamadas (MLP)** inteiramente em C puro para resolver um problema de classificação não-linearmente separável: dado um ponto `(x, y)`, prever se ele está **dentro ou fora de um círculo** de raio 1.0 centrado na origem.

```
Entrada (2)  →  Camada Oculta (8)  →  Saída (1)
   x, y             sigmoide           0 ou 1
```

**Por que isso é difícil?** A fronteira entre dentro/fora é uma *curva* — nenhum perceptron simples resolve isso. É matematicamente equivalente ao XOR: exige camada oculta obrigatoriamente.

- ✅ **Zero dependências** — nem mesmo `math.h` é usada
- ✅ Exponencial implementada via **série de Taylor** (100 termos)
- ✅ Raiz quadrada via **método de Newton-Raphson** (50 iterações)
- ✅ **Gerador LCG** (Linear Congruential Generator) para dados pseudoaleatórios reproduzíveis
- ✅ **Inicialização Xavier** (`1/√n`) para evitar saturação da sigmoide
- ✅ **200 pontos de treino** e **50 de teste** gerados dinamicamente
- ✅ **30.000 épocas** de treinamento com monitoramento do erro MSE
- ✅ Acurácia superior a **90% no conjunto de teste**
- ✅ Demonstração manual com pontos na borda da fronteira de decisão

<details>
<summary>📊 Ver exemplo de saída</summary>

```
========================================
   REDE NEURAL EM C PURO
   Problema: CIRCULO vs. FORA
========================================

Dados de treino : 200 pontos
Dados de teste  : 50 pontos
Arquitetura     : 2 -> 8 -> 1
Taxa de aprendizado: 0.30
Épocas: 30000

--- TREINAMENTO ---
Epoca     0  |  Erro MSE: 0.289541
Epoca  5000  |  Erro MSE: 0.041832
Epoca 10000  |  Erro MSE: 0.018754
Epoca 15000  |  Erro MSE: 0.012301
Epoca 20000  |  Erro MSE: 0.009876
Epoca 25000  |  Erro MSE: 0.008412
Epoca 29999  |  Erro MSE: 0.007654

--- ACURÁCIA ---
Treino : 192/200 = 96.0%
Teste  :  47/50  = 94.0%

--- DEMONSTRAÇÃO (pontos conhecidos) ---
x        y        distancia  saida      correto?
----------------------------------------------------
0.00     0.00     0.0000     0.971243   OK
0.50     0.50     0.7071     0.893451   OK
0.80     0.80     1.1314     0.089234   OK
1.50     0.00     1.5000     0.012341   OK
0.99     0.00     0.9900     0.951234   OK
1.01     0.00     1.0100     0.048765   OK
```

</details>

**Para compilar e executar:**
```bash
gcc RedeNeural_Circulo.c -o RedeNeural_Circulo
./RedeNeural_Circulo
```

---

### 🌐 Sistema de Cadastro de Usuários
> Aplicação web completa com CRUD, arquitetura modular e persistência local

**Tecnologias:** JavaScript ES6 · jQuery · HTML5 · CSS3 · localStorage · Cookies

- ✅ Operações de **criar, ler, atualizar e excluir** usuários
- ✅ Arquitetura **MVC** com separação de responsabilidades (model, view, controller)
- ✅ Persistência de dados via **localStorage e cookies**
- ✅ Interface responsiva com **tema claro/escuro** dinâmico
- ✅ Validação de formulários no lado do cliente

---

### ⚙️ Calculadora Industrial de Peso de Chapas
> Sistema web com servidor Python para cálculo técnico de chapas metálicas

**Tecnologias:** Python · JavaScript ES6+ · HTML5 · CSS3 · Servidor HTTP

- ✅ Fórmula técnica real com **densidade do aço (7,85 kg/dm³)**
- ✅ **Servidor HTTP local em Python** com handler customizado
- ✅ Acesso simultâneo de **múltiplos dispositivos** na mesma rede
- ✅ Classe `CalculadoraChapa` com **orientação a objetos** em JS
- ✅ CRUD completo de registros com persistência via localStorage
- ✅ Scripts de inicialização para **Windows (.bat) e Linux/Mac (.sh)**

---

### 🐍 Lembrete de Hidratação — Script de Automação
> Script Python de automação com notificações nativas do sistema operacional

**Tecnologias:** Python · plyer · pythonw

- ✅ Notificações nativas via biblioteca **plyer**
- ✅ Execução em **segundo plano** sem abrir janela de console
- ✅ **Inicialização automática** pelo diretório Startup do Windows
- ✅ Intervalo e mensagem totalmente configuráveis

---

## 🎓 Formação & Certificações

| Instituição | Curso | Situação |
|---|---|---|
| 🎓 Universidade Cruzeiro do Sul | Análise e Desenvolvimento de Sistemas | Cursando – 3º Semestre |
| 📜 Senac São Paulo | Excel Básico | Concluído – 2019 |
| 📜 Senac São Paulo | Perfil Centrado em Resultados | Concluído – 2019 |

---

## 🌐 Inglês intermediário para leitura de documentação técnica

---

<div align="center">

### 💬 Vamos conversar?

Estou em busca de oportunidade de **estágio em desenvolvimento de sistemas**.<br>
Se você tem uma vaga ou quer trocar ideia sobre tecnologia, fique à vontade!

[![LinkedIn](https://img.shields.io/badge/Me_chama_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/nicolas-pinheiro-menezes)
[![Email](https://img.shields.io/badge/Manda_um_email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nicolaspinheiro26@outlook.com)

---

![Visitor Count](https://komarev.com/ghpvc/?username=nicolas-pinheiro-menezes&color=0A66C2&style=for-the-badge&label=Visitas+ao+perfil)

*Desenvolvido com 💙 em São Paulo*

</div>
