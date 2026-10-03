from pathlib import Path

readme = r"""# 🏋️ Projeto APEX

> Aplicação web responsiva para acompanhamento de treino, dieta e evolução física, com foco em organização, consistência e progresso ao longo do tempo.

O **Projeto APEX** é uma aplicação desenvolvida em **HTML, CSS e JavaScript puro** para centralizar um planejamento de evolução física em um único lugar.

A aplicação reúne rotina de treinos, plano alimentar, suplementação, metas, medições corporais, gráficos de progresso, checklists e backup dos dados — tudo em uma interface responsiva e pensada para uso no celular.

---

## ✨ Funcionalidades

### 🏋️ Treinos

- Divisão semanal de treinos
- Seleção automática do dia
- Exercícios organizados por grupo muscular
- Séries, repetições, descanso e RIR
- Destaque para exercícios prioritários
- Registro de carga e repetições por série
- Histórico do último treino
- Registro específico para cardio
- Progressão de carga baseada no desempenho
- Persistência automática dos dados

### 🍽️ Dieta

- Plano alimentar para:
  - dias de treino
  - dias sem treino
- Controle de calorias e macronutrientes
- Acompanhamento de:
  - proteínas
  - carboidratos
  - gorduras
  - calorias
- Checklist diário das refeições
- Barra de progresso da dieta
- Descrição da função de cada refeição

### 💊 Suplementação

Área dedicada ao acompanhamento dos suplementos planejados.

Permite visualizar:

- suplemento
- classificação
- dose
- observações
- checklist diário

### 🎯 Metas

O projeto possui uma área completa de acompanhamento da evolução física.

Inclui:

- perfil inicial
- peso atual
- percentual de gordura
- circunferência do braço
- circunferência abdominal
- metas por fase
- diagnóstico por grupo muscular
- planejamento de periodização
- checklist de objetivos
- critérios de ajuste
- recuperação e estilo de vida

### 📈 Gráfico de progresso

As medições registradas alimentam automaticamente um gráfico de evolução.

O gráfico acompanha:

- peso corporal
- percentual de gordura
- meta da fase atual

Também é possível visualizar a evolução percentual em relação ao objetivo definido.

### 💾 Persistência local

Os dados são armazenados diretamente no navegador utilizando **LocalStorage**.

Isso significa que o projeto funciona sem banco de dados ou backend para manter:

- registros de treino
- cargas e repetições
- refeições concluídas
- suplementos
- medições corporais
- checklists
- última aba utilizada

### 📦 Backup e restauração

O Projeto APEX permite exportar todos os dados para um arquivo `.json`.

Depois, esse arquivo pode ser importado novamente para restaurar o histórico da aplicação.

Isso facilita:

- troca de dispositivo
- criação de backups
- proteção do histórico
- recuperação dos registros

---

## 🛠️ Tecnologias utilizadas

<div>
  <img align="center" alt="HTML5" height="40" width="50" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg">
  <img align="center" alt="CSS3" height="40" width="50" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg">
  <img align="center" alt="JavaScript" height="40" width="50" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg">
</div>

<br>

Além das tecnologias principais, o projeto utiliza:

- **LocalStorage API**
- **FileReader API**
- **Blob API**
- **SVG**
- **Google Fonts**
- **CSS Grid**
- **Flexbox**
- **Media Queries**
- **Responsive Design**

---

## 🧠 Conceitos aplicados

Durante o desenvolvimento foram utilizados conceitos como:

- manipulação do DOM
- eventos em JavaScript
- armazenamento local
- serialização com JSON
- renderização dinâmica de componentes
- tratamento de formulários
- manipulação de datas
- gráficos utilizando SVG
- design responsivo
- organização de estado da aplicação
- importação e exportação de arquivos
- experiência mobile-first

---

## 📱 Interface

O Projeto APEX foi desenvolvido com foco em uma experiência simples e responsiva.

A navegação principal possui três áreas:

```text
Projeto APEX
│
├── 🏋️ Treino
│   ├── Treinos da semana
│   ├── Exercícios
│   ├── Séries
│   ├── Carga
│   ├── Repetições
│   └── Histórico
│
├── 🍽️ Dieta
│   ├── Dia de treino
│   ├── Dia sem treino
│   ├── Macronutrientes
│   ├── Refeições
│   └── Suplementação
│
└── 🎯 Metas
    ├── Perfil
    ├── Evolução corporal
    ├── Gráfico
    ├── Diagnóstico
    ├── Periodização
    ├── Objetivos
    └── Recuperação
```

---

## 🚀 Como executar

O projeto não necessita de instalação de dependências.

### 1. Clone o repositório

```bash
git clone https://github.com/J040P/NOME-DO-REPOSITORIO.git
```

### 2. Entre na pasta

```bash
cd NOME-DO-REPOSITORIO
```

### 3. Abra o arquivo principal

Abra o arquivo:

```text
index.html
```

diretamente no navegador.

Também é possível utilizar a extensão **Live Server** no VS Code.

---

## 📂 Estrutura atual

```text
projeto-apex/
│
├── index.html
└── README.md
```

Na versão atual, HTML, CSS e JavaScript estão concentrados em uma única aplicação front-end.

Uma evolução futura do projeto pode separar a estrutura em:

```text
projeto-apex/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── app.js
│   ├── treino.js
│   ├── dieta.js
│   └── progresso.js
│
├── assets/
│   └── images/
│
└── README.md
```

---

## 🔐 Dados e privacidade

Os registros ficam armazenados localmente no navegador do usuário.

A versão atual:

- não utiliza servidor
- não possui autenticação
- não envia dados para banco externo
- não depende de API para armazenar o histórico

> Limpar os dados do navegador pode apagar o histórico salvo. Por isso, utilize a função de **backup** regularmente.

---

## 🗺️ Roadmap

Algumas possibilidades para evolução do Projeto APEX:

- [ ] Separar HTML, CSS e JavaScript em módulos
- [ ] Transformar a aplicação em PWA
- [ ] Criar autenticação de usuários
- [ ] Adicionar backend
- [ ] Sincronizar dados em nuvem
- [ ] Criar banco de dados
- [ ] Criar dashboard avançado
- [ ] Adicionar gráficos de volume de treino
- [ ] Histórico completo por exercício
- [ ] Recordes pessoais
- [ ] Controle de progressão automática
- [ ] Notificações de treino e refeições
- [ ] Modo offline instalável
- [ ] Exportação de relatórios
- [ ] Versão multiusuário

---

## 🎯 Objetivo do projeto

Além da aplicação prática, o Projeto APEX foi desenvolvido como forma de aplicar conhecimentos de **desenvolvimento front-end e lógica de programação** em um problema real.

O projeto trabalha conceitos importantes de Engenharia de Software, como organização de informações, persistência de dados, experiência do usuário, responsividade e evolução incremental de uma aplicação.

---

## ⚠️ Aviso

O Projeto APEX é um projeto educacional e de organização pessoal.

As informações relacionadas a treino, alimentação e suplementação não substituem acompanhamento individual de profissionais de **Educação Física, Nutrição ou Saúde**.

---

## 👨🏽‍💻 Autor

Desenvolvido por **João Pedro Paranhos**.

[![GitHub](https://img.shields.io/badge/GitHub-J040P-181717?style=for-the-badge&logo=github)](https://github.com/J040P)

---

## ⭐ Apoie o projeto

Se você gostou do Projeto APEX, deixe uma **⭐ no repositório**.

Isso ajuda a acompanhar a evolução do projeto e fortalece meu portfólio como desenvolvedor.

---

<p align="center">
  <strong>PROJETO APEX</strong><br>
  Treino. Consistência. Evolução.
</p>
"""

path = Path("/mnt/data/README_PROJETO_APEX.md")
path.write_text(readme, encoding="utf-8")
print(f"Arquivo criado: {path}")
