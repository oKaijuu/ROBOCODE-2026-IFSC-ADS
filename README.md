<div align="center">

<img src="https://media1.tenor.com/m/LzC8ISbABmoAAAAd/%EA%B8%B0%EB%AA%A8%EC%B0%8C.gif" width="100%" alt="Madara V3.1" />

# ROBOCODE · IFSC ADS 2026

### Desenvolvimento, evolução e controle de versão de robôs autônomos

**Um projeto de programação em Java desenvolvido no Robocode e organizado com Git e GitHub.**

[![Java](https://img.shields.io/badge/Linguagem-Java-cc3333?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Robocode](https://img.shields.io/badge/Plataforma-Robocode-6f42c1?style=for-the-badge)](https://robocode.sourceforge.io/)
[![Git](https://img.shields.io/badge/Versionamento-Git-f05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Versões](https://img.shields.io/badge/Madara-V1%20%7C%20V2%20%7C%20V3%20%7C%20V3.1-bb8f35?style=for-the-badge)](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/branches)

**Idioma / Language:** [Português](#versao-em-portugues) · [English](#english-version)

[**Baixar Madara V3.1 (.jar)**](./TriStateRobots.MadaraV3_1_3.1.jar) · [Linha de robôs](#linha-de-robos) · [Estrutura Git](#estrutura-do-git)

</div>

---

<a id="versao-em-portugues"></a>

# Versão em português

## 1. Sobre o projeto

Este repositório reúne o desenvolvimento de robôs autônomos para o [Robocode](https://robocode.sourceforge.io/), ambiente de programação no qual tanques controlados por código Java competem em arenas de batalha.

O projeto começou com o **StationaryTracker**, utilizado como implementação inicial e referência de comparação. A partir dele, foram desenvolvidas diferentes gerações do **Madara**, identificadas como V1, V2, V3 e V3.1. Cada versão representa uma etapa de experimentação e aprimoramento das estratégias de combate, movimentação e tomada de decisão.

Além da programação dos robôs, o repositório aplica conceitos de **Git e GitHub** para registrar alterações, manter versões independentes, organizar experimentos e documentar a evolução do desenvolvimento.

O projeto também faz parte das atividades acadêmicas de Introdução à Computação do IFSC - ADS.

## 2. Objetivos da atividade

- Desenvolver e testar robôs autônomos utilizando Java e a API do Robocode.
- Aplicar conceitos de lógica de programação na construção de estratégias de combate.
- Compreender o controle de versão e sua importância no desenvolvimento de software.
- Utilizar repositórios, branches e commits para organizar a evolução do código.
- Aplicar Pull Requests como mecanismo de revisão e integração de alterações.
- Comparar implementações e preservar versões anteriores para consulta e experimentação.

## 3. Desenvolvimento e evolução dos robôs

O desenvolvimento foi organizado em etapas. A implementação inicial serviu como referência, enquanto as versões seguintes permitiram experimentar mudanças de comportamento e estrutura sem perder o histórico das soluções anteriores.

<a id="linha-de-robos"></a>

### Linha de robôs

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://media1.tenor.com/m/EIUK28UjRqUAAAAC/china-artillery.gif" width="220" height="124" alt="StationaryTracker" />
      <h3>StationaryTracker</h3>
      <strong>Implementação inicial</strong>
      <p>Primeiro robô do projeto e referência para observar e comparar as versões seguintes.</p>
      <a href="https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/stationary-tracker">Consultar branch</a>
    </td>
    <td width="50%" align="center">
      <img src="https://media1.tenor.com/m/xwKNvNW00NEAAAAC/madara.gif" width="220" height="124" alt="Madara V1" />
      <h3>Madara V1</h3>
      <strong>Primeira geração</strong>
      <p>Primeira implementação da série Madara, mantida em uma branch própria.</p>
      <a href="https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v1">Consultar branch</a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://media1.tenor.com/m/xaurczvDhkwAAAAd/naruto-uchiha-madara.gif" width="220" height="124" alt="Madara V2" />
      <h3>Madara V2</h3>
      <strong>Segunda geração</strong>
      <p>Iteração posterior, separada para acompanhar e comparar as mudanças em relação à V1.</p>
      <a href="https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v2">Consultar branch</a>
    </td>
    <td width="50%" align="center">
      <img src="https://media1.tenor.com/m/EpgxcRD1ydsAAAAd/madara-uchiha.gif" width="220" height="124" alt="Madara V3" />
      <h3>Madara V3</h3>
      <strong>Aprendizado e experimentação</strong>
      <p>Versão que incorpora mecanismos de aprendizado e mantém seus dados associados.</p>
      <a href="https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3">Consultar branch</a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="100%" align="center">
      <img src="https://media1.tenor.com/m/LzC8ISbABmoAAAAd/%EA%B8%B0%EB%AA%A8%EC%B0%8C.gif" width="220" height="124" alt="Madara V3.1" />
      <h3>Madara V3.1</h3>
      <strong>Otimização estrutural</strong>
      <p>Refatoração da avaliação de movimentação da V3 para reduzir cálculos redundantes, preservando a pontuação de combate e a compatibilidade dos dados de aprendizado.</p>
      <a href="https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3.1">Consultar branch</a>
    </td>
  </tr>
</table>

### Experimento adicional

A branch <code>experiment/madara-v3-melee-movement</code> mantém uma linha experimental de movimentação para batalhas com múltiplos robôs. Ela permite testar alterações sem misturá-las diretamente às versões principais.

### Versão compilada para uso

<div align="center">

## Madara V3.1 · Download

[**TriStateRobots.MadaraV3_1_3.1.jar — Baixar arquivo JAR**](./TriStateRobots.MadaraV3_1_3.1.jar)

</div>

O arquivo JAR disponibilizado na <code>main</code> é a versão empacotada do Madara V3.1. Ele pode ser instalado diretamente no Robocode, sem necessidade de compilar o código-fonte.

1. Baixe o arquivo JAR pelo link acima.
2. Copie-o para a pasta <code>robots</code> da instalação do Robocode (por exemplo, <code>D:\robocode\robots</code> no Windows ou <code>~/robocode/robots</code> no Linux).
3. Abra ou reinicie o Robocode e atualize a lista de robôs, se necessário.
4. Selecione <code>TriStateRobots.MadaraV3_1</code> para iniciar uma batalha.

O código-fonte editável e a configuração da versão estão na [branch <code>madara-v3.1</code>](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3.1).

## 4. Estrutura do Git utilizada

O Git foi utilizado para registrar a evolução do projeto e manter diferentes implementações organizadas. O GitHub hospeda o repositório remoto, permitindo consultar arquivos, histórico de alterações, branches e Pull Requests.

### Repositório e organização

O projeto está organizado em um repositório principal. A branch <code>main</code> concentra a documentação de entrada e o JAR pronto para uso. As implementações de desenvolvimento são mantidas em branches específicas, evitando que experimentos e versões anteriores sejam confundidos com o pacote principal.

### Branches

| Branch | Finalidade | Conteúdo |
|---|---|---|
| [main](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/main) | Referência principal e distribuição | README, documentação e JAR do Madara V3.1 |
| [stationary-tracker](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/stationary-tracker) | Implementação inicial | Código do StationaryTracker |
| [madara-v1](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v1) | Primeira versão | Código da V1 |
| [madara-v2](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v2) | Segunda versão | Código da V2 |
| [madara-v3](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3) | Terceira versão | Código e dados de aprendizado da V3 |
| [madara-v3.1](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3.1) | Desenvolvimento da V3.1 | Código e configuração da V3.1 |
| [experiment/madara-v3-melee-movement](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/experiment/madara-v3-melee-movement) | Experimentação | Testes de movimentação em batalhas com múltiplos robôs |

### Commits

Os commits registram alterações realizadas no repositório. Mensagens objetivas ajudam a identificar o propósito de cada mudança e tornam o histórico mais compreensível.

O histórico pode ser consultado diretamente na página de [commits do projeto](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/commits/main). Exemplos de alterações incluem a inclusão do JAR compilado e a atualização das instruções de instalação.

### Pull Requests

Pull Requests permitem apresentar alterações de uma branch para outra, revisar diferenças e organizar a integração do código. Neste repositório, foram abertas solicitações para apresentar as versões e organizar suas implementações em relação à <code>main</code>.

As solicitações podem ser consultadas na página de [Pull Requests](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/pulls). Uma Pull Request aberta não significa que as alterações já foram mescladas; seu estado deve ser verificado na própria página.

### Convenções de organização

- Manter cada geração do Madara em sua própria branch.
- Preservar o StationaryTracker como referência inicial.
- Evitar o envio de arquivos <code>.class</code> gerados e robôs temporários de teste.
- Manter arquivos de configuração e dados necessários junto à versão correspondente.
- Não compartilhar arquivos de aprendizado entre V3 e V3.1 durante a execução: cada versão mantém seu próprio diretório de dados.

## 5. Resultados e aprendizados

A atividade resultou em um repositório com diferentes gerações de robôs, histórico de alterações, branches específicas para desenvolvimento e experimentação, Pull Requests e uma versão compilada pronta para instalação.

Durante o processo, foram aplicados conceitos de programação em Java, organização de código, controle de versão e documentação técnica. A separação das versões em branches permite consultar implementações anteriores e acompanhar a evolução sem depender de cópias manuais dos arquivos.

A utilização de commits torna as mudanças rastreáveis. Já as Pull Requests oferecem um fluxo organizado para apresentar e avaliar alterações antes de uma possível integração.

Entre os desafios técnicos do projeto estão manter a compatibilidade do robô com o ambiente Robocode, organizar arquivos de configuração e dados de aprendizado e disponibilizar uma versão compilada que possa ser executada sem recompilação.

## 6. Conclusão

O desenvolvimento do projeto permitiu aplicar conhecimentos de programação e controle de versão em uma atividade prática. A construção de diferentes robôs e a organização de suas implementações demonstram a importância de manter um histórico confiável, separar experimentos e documentar decisões técnicas.

O uso combinado de Git e GitHub contribuiu para tornar o desenvolvimento mais organizado e rastreável. Esses recursos podem ser aplicados em projetos futuros, especialmente quando há necessidade de manter diferentes versões, revisar alterações e preservar a evolução do software.

## 7. Anexos e documentação complementar

Os materiais abaixo complementam a documentação e permitem verificar o desenvolvimento do projeto diretamente nas fontes:

- [Código-fonte e versões do projeto](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/branches).
- [Histórico de commits](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/commits/main).
- [Pull Requests](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/pulls).
- [Arquivo JAR do Madara V3.1](./TriStateRobots.MadaraV3_1_3.1.jar).
- [Script de instalação Linux](./scripts/setup-robocode-linux.sh).

Capturas de tela das batalhas, do histórico de commits e das Pull Requests podem ser adicionadas nesta seção como evidências visuais da execução e do uso das ferramentas.

---

## Instalação automática do Robocode no Linux

O projeto inclui um instalador para preparar o ambiente e instalar os robôs. Ele foi pensado para ambientes Ubuntu/Debian de laboratório e não exige privilégios de administrador.

### Instalação rápida

Execute no terminal:

~~~bash
curl -fsSL https://raw.githubusercontent.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/main/scripts/setup-robocode-linux.sh -o /tmp/setup-robocode-linux.sh
bash /tmp/setup-robocode-linux.sh
~~~

O script utiliza instalações existentes de Git, curl e Java. Ele não executa <code>apt</code>, <code>apt-get</code>, <code>sudo</code> ou gerenciadores de pacotes do sistema. Caso algum comando necessário não esteja disponível, a execução é interrompida com uma indicação do que precisa ser fornecido pelo administrador do ambiente.

Por padrão, o Robocode é instalado em <code>~/robocode</code>. O instalador ajusta o lançador original <code>~/robocode/robocode.sh</code>, alterando <code>. ./set_java_options.sh</code> para <code>./set_java_options.sh</code>, e cria um atalho no menu de aplicativos que aponta diretamente para esse lançador. Não é criado um lançador alternativo em <code>~/.local/bin</code>.

O instalador busca as branches do projeto e instala os arquivos-fonte do StationaryTracker e das versões Madara para desenvolvimento. Para uso direto da versão V3.1 sem compilação, utilize o [JAR disponibilizado acima](./TriStateRobots.MadaraV3_1_3.1.jar).

### Compatibilidade dos dados de aprendizado da V3.1

A V3.1 deriva da V3 e utiliza o mesmo nome e formato de arquivo de aprendizado. Durante a instalação, o arquivo de aprendizado da V3 é copiado para o diretório de dados próprio da V3.1 somente se o arquivo correspondente ainda não existir.

- V3: <code>~/robocode/robots/TriStateRobots/MadaraV3.data/madara-v3-learning.dat</code>
- V3.1: <code>~/robocode/robots/TriStateRobots/MadaraV3_1.data/madara-v3-learning.dat</code>

Arquivos existentes não são sobrescritos. Assim, a V3.1 pode iniciar com o estado de aprendizado disponível da V3, mas cada versão mantém seu progresso separado durante a execução. Se o arquivo da V3 não estiver disponível no repositório, o instalador não realiza a cópia inicial.

### Iniciar o Robocode

Execute:

~~~bash
~/robocode/robocode.sh
~~~

Se a instalação estiver em outro diretório, substitua <code>~/robocode</code> pelo caminho correspondente. Caso o Robocode ainda não esteja instalado, escolha <code>~/robocode</code> como diretório de instalação no instalador gráfico.

No Robocode, verifique se o diretório raiz dos robôs está configurado como:

~~~text
~/robocode/robots
~~~

Se os robôs não aparecerem, adicione esse diretório nas configurações de caminhos de robôs e reinicie o aplicativo.

**Importante:** se o ambiente do laboratório apagar o diretório pessoal ao desligar, o instalador e os dados de aprendizado locais também serão removidos. Mantenha o comando de instalação disponível para executar novamente após uma redefinição.

---

<a id="english-version"></a>

# English version

[Voltar para português](#versao-em-portugues)

## 1. Project overview

This repository contains the development of autonomous robots for [Robocode](https://robocode.sourceforge.io/), a programming environment where Java-controlled tanks compete in battle arenas.

The project started with **StationaryTracker**, the initial implementation and comparison baseline. Further development introduced the **Madara** series: V1, V2, V3, and V3.1. Each version represents a stage of experimentation and refinement in combat strategies, movement, and decision-making.

The repository also applies **Git and GitHub** concepts to track changes, maintain independent versions, organize experiments, and document the development process.

The project is also part of the academic activities for Introduction to Computing at IFSC – ADS.

## 2. Activity objectives

- Develop and test autonomous robots using Java and the Robocode API.
- Apply programming logic to build combat strategies.
- Understand version control and its role in software development.
- Use repositories, branches, and commits to organize code evolution.
- Apply Pull Requests to present, review, and integrate changes.
- Compare implementations while preserving earlier versions for reference and experimentation.

## 3. Development and robot evolution

Development was organized into stages. The initial implementation provided a baseline, while subsequent versions enabled experiments with behavior and structure without losing the history of previous solutions.

### Robot lineup

| Robot | Purpose |
|---|---|
| StationaryTracker | Initial implementation and comparison baseline. |
| Madara V1 | First generation of the Madara series. |
| Madara V2 | Subsequent iteration, maintained separately for comparison. |
| Madara V3 | Version incorporating learning mechanisms and associated data. |
| Madara V3.1 | Structural refactoring of V3's movement evaluation to reduce redundant calculations while preserving combat scoring and learning-data compatibility. |

An additional branch, <code>experiment/madara-v3-melee-movement</code>, contains movement experiments for multi-robot battles.

### Packaged version

The JAR available on <code>main</code> is the packaged Madara V3.1 build. It can be installed directly in Robocode without compiling the Java source.

1. Download [<code>TriStateRobots.MadaraV3_1_3.1.jar</code>](./TriStateRobots.MadaraV3_1_3.1.jar).
2. Copy it to the Robocode <code>robots</code> directory.
3. Open or restart Robocode and refresh the robot list if necessary.
4. Select <code>TriStateRobots.MadaraV3_1</code> to start a battle.

Editable source code and configuration are available in the [<code>madara-v3.1</code> branch](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3.1).

## 4. Git structure

Git was used to track project changes and keep different implementations organized. GitHub hosts the remote repository and provides access to files, history, branches, and Pull Requests.

### Branches

| Branch | Purpose |
|---|---|
| [main](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/main) | Main reference, documentation, and packaged Madara V3.1 JAR. |
| [stationary-tracker](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/stationary-tracker) | Initial StationaryTracker implementation. |
| [madara-v1](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v1) | First Madara version. |
| [madara-v2](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v2) | Second Madara version. |
| [madara-v3](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3) | Third version and its learning data. |
| [madara-v3.1](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/madara-v3.1) | V3.1 source and configuration. |
| [experiment/madara-v3-melee-movement](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/tree/experiment/madara-v3-melee-movement) | Movement experiments for multi-robot battles. |

### Commits

Commits record repository changes. Clear messages help identify the purpose of each change and make the project history easier to understand.

See the [project commit history](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/commits/main).

### Pull Requests

Pull Requests provide a way to present branch changes, review differences, and organize code integration. This repository contains requests for presenting versions and organizing their implementations in relation to <code>main</code>.

See the [Pull Requests page](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/pulls). An open Pull Request does not mean its changes have already been merged; check its current state on GitHub.

## 5. Results and learning outcomes

The activity resulted in a repository containing multiple robot generations, a change history, dedicated development and experiment branches, Pull Requests, and a packaged version ready to install.

The process applied Java programming, code organization, version control, and technical documentation. Keeping versions in separate branches makes earlier implementations available for reference and allows development to be tracked without relying on manual copies.

Commits make changes traceable, while Pull Requests provide an organized workflow for presenting and evaluating changes before potential integration.

Technical challenges include maintaining compatibility with the Robocode environment, organizing configuration and learning-data files, and providing a packaged build that can run without recompilation.

## 6. Conclusion

The project provided practical experience with programming and version control. Developing different robots and organizing their implementations demonstrated the importance of maintaining a reliable history, separating experiments, and documenting technical decisions.

Using Git and GitHub together made development more organized and traceable. These practices can be applied to future projects that require version management, change review, and preservation of software evolution.

## 7. Appendices and additional documentation

- [Project source code and branches](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/branches).
- [Commit history](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/commits/main).
- [Pull Requests](https://github.com/oKaijuu/ROBOCODE-2026-IFSC-ADS/pulls).
- [Madara V3.1 JAR](./TriStateRobots.MadaraV3_1_3.1.jar).
- [Linux installation script](./scripts/setup-robocode-linux.sh).

Battle screenshots, commit examples, and Pull Request screenshots can be added here as visual evidence of execution and version-control practices.

---

<div align="center">

<img src="https://media1.tenor.com/m/kU3OB3wwHx8AAAAC/madara-naruto.gif" width="180" alt="Madara" />

**Construído por iteração. Avaliado em batalha.**  
**Built through iteration. Evaluated in battle.**

<sub>Robocode · IFSC ADS · 2026</sub>

[Voltar ao português](#versao-em-portugues) · [Back to English](#english-version) · [README anterior](./README-LEGACY.md)

</div>
