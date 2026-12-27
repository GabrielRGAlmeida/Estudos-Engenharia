# Laboratório virtual e metodologia

[Voltar ao índice](../README.md) · [Grade curricular](grade-curricular.md)

## Software

Priorizar Linux e ferramentas gratuitas ou de código aberto quando disponíveis. Alguns serviços possuem modalidades gratuitas limitadas; FEMM pode exigir Wine. Simulações tridimensionais de alta resolução podem exceder a memória e o desempenho disponíveis em um Steam Deck.

| Ferramenta | Aplicação |
|---|---|
| [Falstad/CircuitJS](https://www.falstad.com/circuit/) | Visualização interativa de circuitos |
| [ngspice](https://ngspice.sourceforge.io/) | SPICE e modelos de componentes |
| [Qucs-S](https://ra3xdh.github.io/) | Circuitos e resposta em frequência |
| [KiCad](https://www.kicad.org/) | Esquemáticos, PCB e arquivos de fabricação |
| [FreeCAD](https://www.freecad.org/) | CAD paramétrico, desenho técnico e FEM |
| [LibreCAD](https://librecad.org/) | Desenho técnico 2D |
| [Wokwi](https://wokwi.com/) | Microcontroladores e periféricos |
| [Renode](https://renode.io/) | Emulação de sistemas embarcados |
| [QEMU](https://www.qemu.org/) | Emulação de arquiteturas |
| [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) | Lógica digital |
| [Verilator](https://www.veripool.org/verilator/) | Simulação de HDL |
| [Yosys](https://yosyshq.net/yosys/) | Síntese lógica |
| [GTKWave](https://gtkwave.sourceforge.net/) | Formas de onda digitais |
| [OpenROAD](https://theopenroadproject.org/) | Projeto físico de circuitos integrados |
| [KLayout](https://www.klayout.de/) / [Magic](http://opencircuitdesign.com/magic/) | Layout de circuitos integrados |
| [DEVSIM](https://devsim.org/) | Física de semicondutores |
| [CalculiX](https://www.calculix.de/) | Simulação estrutural e térmica |
| [Elmer FEM](https://www.elmerfem.org/) | Simulação multifísica |
| [FEMM](https://www.femm.info/) | Magnetostática e eletrostática 2D |
| [OpenFOAM](https://openfoam.org/) | CFD |
| [openEMS](https://www.openems.de/) | Eletromagnetismo FDTD |
| [Gmsh](https://gmsh.info/) | Malhas numéricas |
| [ParaView](https://www.paraview.org/) | Visualização científica |
| [GNU Octave](https://octave.org/) | Análise numérica, processamento de sinais e controle |
| [OpenModelica](https://openmodelica.org/) | Modelagem de sistemas multifísicos |
| [MuJoCo](https://mujoco.org/) | Dinâmica e robótica |
| [ROS 2](https://www.ros.org/) / [Gazebo](https://gazebosim.org/) | Robótica e sensores |
| [Blender](https://www.blender.org/) | Visualização, renderização e apresentação |

Instalação inicial: FreeCAD, KiCad, ngspice (ou Qucs-S), Falstad e Wokwi. As últimas duas ferramentas podem ser usadas no navegador. Introduzir as demais progressivamente.

## Metodologia de estudo

1. Estudar a teoria e identificar as hipóteses físicas.
2. Resolver um problema analiticamente sempre que possível.
3. Implementar ou configurar um experimento numérico.
4. Comparar resultados com a solução analítica, diretivas de projeto ou simulador de referência.
5. Estudar convergência, estabilidade, tolerâncias, sensibilidade e incerteza.
6. Aplicar o conhecimento a um projeto integrador.
7. Documentar o modelo, software/versão, parâmetros, resultados e limitações.

### Experimentos iniciais

- Medição de tensão, corrente e potência em circuitos resistivos.
- Verificação de Kirchhoff, Thévenin e Norton.
- Curva I–V de resistor e diodo com modelo ideal e modelo realista.
- Circuitos RC e RL: resposta transitória e constante de tempo.
- Circuito RLC: frequência natural, amortecimento e ressonância.
- Análise de esforços em treliça e viga; comparar teoria de barras com FEM.
- Simulação de GPIO, PWM e aquisição ADC.
- Projeto de gabinete cotado; exportação de PCB em STEP para CAD.
- Verificação do esquemático (ERC) e layout (DRC).

## Simuladores próprios

| Projeto | Método principal | Validação |
|---|---|---|
| Circuitos resistivos | Análise nodal modificada | ngspice |
| Circuitos dinâmicos | Integração numérica de EDOs/DAEs | ngspice, solução RC/RLC |
| Transporte de calor | Equação do calor, FDM/FEM | solução 1D, Elmer |
| Eletrostática | Poisson/Laplace | capacitor plano, Elmer |
| Estruturas | FEM | viga simples, CalculiX |
| Eletromagnetismo | Maxwell, FDTD | onda plana, openEMS |
| Fluidos | Navier–Stokes, FVM/FDM | escoamento laminar, OpenFOAM |
| Semicondutores | Poisson e deriva-difusão | DEVSIM |
| Processadores | ISA, máquinas de estado e HDL | testes unitários e Verilator |

A experiência em C++ e compute shaders pode ser aproveitada especialmente em FDTD, FEM, CFD e aceleração de estruturas espaciais. Comparações quantitativas devem incluir unidades, discretização, condições iniciais e de contorno, erro e custo computacional.

## Modelo de relatório

- Objetivo e pergunta de investigação.
- Revisão teórica, hipóteses e equações.
- Parâmetros e condições iniciais/de contorno.
- Procedimento e arquivos de simulação.
- Resultados numéricos, gráficos e comparação.
- Erro, convergência, limitações e possibilidade de reproduzir.
- Conclusão e próximos passos.

## Limitações e transição física

Simulação não substitui experiência de montagem, soldagem, metrologia, medições físicas, fabricação, ruído, defeitos, fadiga, comportamento térmico real nem segurança de máquinas. Introduzir práticas físicas de baixa tensão quando for possível e seguro, registrar medições e revisar modelos. A formação autodidata não concede diploma ou habilitação profissional.
