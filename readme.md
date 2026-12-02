# Computational Modeling and Simulation of Dynamical Systems

**Modelagem Computacional e Simulação de Sistemas Dinâmicos**

Undergraduate research repository focused on computational dynamics, numerical simulation, and visualization of dynamical systems using Python.  
Repositório de iniciação científica voltado para dinâmica computacional, simulação numérica e visualização de sistemas dinâmicos utilizando Python.

---

## Available studies / Estudos disponíveis

| Study | Status |
|---|---|
| [Simple harmonic oscillator](Simple%20Harmonic%20Oscillator/Simple%20Harmonic%20Oscillator.py) | Python simulation and visualization |
| [ODE solver comparison](Simple%20Harmonic%20Oscillator/SHO%20Differential%20Equation%20Solvers.py) | Analytical reference, Euler–Richardson, RK4, Velocity Verlet and predictor–corrector |
| [Numerical method examples](Library/ODE%20Methods%20Explained/) | Individual educational implementations |
| Damped and forced oscillators | Placeholder files; not yet implemented |

### Quick start / Execução

Run from a local desktop with a graphical Matplotlib backend:

```bash
git clone https://github.com/Pedro-fcosta/Computational-Modeling-and-Simulation-of-Dynamical-Systems.git
cd Computational-Modeling-and-Simulation-of-Dynamical-Systems
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt
python "Simple Harmonic Oscillator/SHO Differential Equation Solvers.py"
```

The interactive oscillator can also be launched with:

```bash
python "Simple Harmonic Oscillator/Simple Harmonic Oscillator.py"
```

These are educational scripts, not a validated general-purpose simulation library.

---

## English

This repository contains the development of an undergraduate research project focused on the computational modeling and simulation of dynamical systems using Python.

The main idea of this repository is to organize different computational dynamics studies into separate folders, where each folder represents a specific physical system or simulation project.

For example, the repository may include independent folders for:

- simple harmonic oscillator;
- damped oscillator;
- pendulum;
- nonlinear systems;
- other future studies related to dynamics, numerical methods, and chaos.

### Objective

The main goal of this project is to study dynamical systems through computational methods, combining:

- physical modeling;
- programming;
- numerical methods;
- graphical visualization;
- simulation of system behavior over time.

### Repository Organization

This repository is intended to grow over time.  
Each folder will represent a different project, model, or dynamical system.

Example of future structure:

```bash
computational-dynamics/
├── simple-harmonic-oscillator/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── damped-oscillator/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── pendulum/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── nonlinear-systems/
│   ├── main.py
│   ├── README.md
│   └── assets/
└── README.md
````

This structure makes the repository easier to organize, document, and expand as new studies and simulations are developed.

### Main Topics

* Dynamical Systems
* Oscillatory Motion
* Differential Equations
* Numerical Simulation
* Computational Physics
* Scientific Programming with Python
* Linear and Nonlinear Systems

### Technologies and Libraries

* Python
* NumPy
* Matplotlib
* Tkinter
* SciPy

### Current and Future Features

* analytical modeling of simple systems;
* numerical solution of differential equations;
* time-response plots;
* animated simulations;
* validation of physical parameters;
* graphical user interfaces;
* comparison between analytical and numerical methods;
* future exploration of nonlinear dynamics and chaos.

### How to Run

See the quick start above for commands matching the actual repository paths.

### Academic Context

This repository is part of an undergraduate research initiative related to computational dynamics, numerical simulation, and the study of dynamical systems.

### Author

**Pedro Fernandes da Costa**

### Research Advisor

**Alexandre Pereira Lima**

### Status

Project in development.

---

## Português (Brasil)

Este repositório contém o desenvolvimento de um projeto de iniciação científica voltado para a modelagem computacional e a simulação de sistemas dinâmicos utilizando Python.

A proposta principal deste repositório é organizar diferentes estudos de dinâmica computacional em pastas separadas, onde cada pasta representa um sistema físico ou projeto de simulação específico.

Por exemplo, o repositório poderá incluir pastas independentes para:

* oscilador harmônico simples;
* oscilador amortecido;
* pêndulo;
* sistemas não lineares;
* outros estudos futuros relacionados à dinâmica, métodos numéricos e caos.

### Objetivo

O principal objetivo deste projeto é estudar sistemas dinâmicos por meio de métodos computacionais, combinando:

* modelagem física;
* programação;
* métodos numéricos;
* visualização gráfica;
* simulação do comportamento do sistema ao longo do tempo.

### Organização do Repositório

Este repositório foi pensado para crescer ao longo do tempo.
Cada pasta representará um projeto, modelo ou sistema dinâmico diferente.

Exemplo de estrutura futura:

```bash
computational-dynamics/
├── simple-harmonic-oscillator/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── damped-oscillator/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── pendulum/
│   ├── main.py
│   ├── README.md
│   └── assets/
├── nonlinear-systems/
│   ├── main.py
│   ├── README.md
│   └── assets/
└── README.md
```

Essa estrutura facilita a organização, a documentação e a expansão do repositório conforme novos estudos e simulações forem sendo desenvolvidos.

### Principais Temas

* Sistemas Dinâmicos
* Movimento Oscilatório
* Equações Diferenciais
* Simulação Numérica
* Física Computacional
* Programação Científica com Python
* Sistemas Lineares e Não Lineares

### Tecnologias e Bibliotecas

* Python
* NumPy
* Matplotlib
* Tkinter
* SciPy

### Funcionalidades Atuais e Futuras

* modelagem analítica de sistemas simples;
* solução numérica de equações diferenciais;
* gráficos de resposta temporal;
* simulações animadas;
* validação de parâmetros físicos;
* interfaces gráficas;
* comparação entre métodos analíticos e numéricos;
* exploração futura de dinâmica não linear e caos.

### Como Executar

Use os comandos da seção Execução acima, que correspondem aos caminhos reais do repositório.

### Contexto Acadêmico

Este repositório faz parte de uma iniciativa de iniciação científica relacionada à dinâmica computacional, simulação numérica e estudo de sistemas dinâmicos.

### Autor

**Pedro Fernandes da Costa**

### Professor Orientador

**Alexandre Pereira Lima**

### Status

Projeto em desenvolvimento.

