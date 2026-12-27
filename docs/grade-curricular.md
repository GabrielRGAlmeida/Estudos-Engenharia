# Grade curricular integrada

[Voltar ao índice](../README.md) · [Bibliografia](bibliografia.md) · [Laboratório](laboratorio.md)

## Princípios

- Unificar cálculo, álgebra linear, probabilidade, programação, circuitos, sinais e controle.
- Preservar a profundidade técnica das três engenharias; usar Mecatrônica para integração.
- Revisar conteúdos já estudados em vez de repetir cursos completos, mediante avaliação.
- Iniciar práticas virtuais imediatamente; comparar modelos analíticos, numéricos e experimentais.
- A ordem, os módulos, a carga estimada e os projetos são adaptações propostas. Os códigos abaixo são disciplinas de referência da USP, não equivalências formais ou pré-requisitos oficiais.

## Aproveitamento da base anterior

| Área | Estratégia |
|---|---|
| Cálculo, álgebra linear, geometria analítica, análise complexa, EDOs, probabilidade | Revisão diagnóstica e aplicação |
| EDPs, análise numérica, otimização | Aprofundamento |
| Matemática discreta, estruturas de dados, algoritmos | Diagnóstico |
| C++ e orientação a objetos | Aproveitar domínio demonstrado |
| Computação gráfica e Blender | Aproveitar; complementar com CAD paramétrico e desenho técnico |
| Eletromagnetismo | Revisão do Moysés, volume 3 |
| Física moderna e mecânica clássica | Revisão e complementação conforme lacunas |
| Química dos materiais, metrologia, fabricação, tolerâncias | Estudo sistemático |

## Módulo 1 — Fundamentos de engenharia

| Disciplina proposta | Conteúdo |
|---|---|
| Circuitos Elétricos I | Carga, corrente, tensão, potência, fontes independentes e dependentes, resistores, Kirchhoff, divisores, análise nodal e de malhas, superposição, Thévenin, Norton, transferência de potência, introdução à junção PN, diodos e LED |
| Mecânica I | Estática, sistemas de forças e momentos, equilíbrio, apoios, treliças, centros de massa e introdução a corpos rígidos |
| Ciência dos Materiais I | Ligações atômicas, cristais, propriedades físicas e defeitos |
| Desenho Técnico | Projeções, cortes, cotas, ajustes, tolerâncias geométricas e CAD paramétrico |
| Microcontroladores I | Binário, hexadecimal, lógica elementar, MOS como chave, memória, GPIO, registradores e compilação cruzada |
| Revisão matemática | Sistemas lineares, cálculo vetorial, unidades, precisão finita |

**Referências USP:** [0323124](https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=0323124), [0323128](https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=0323128), [PME3100](https://uspdigital.usp.br/jupiterweb/obterDisciplina?sgldis=PME3100).

**Projeto:** instrumento eletrônico virtual com sensor, microcontrolador e gabinete CAD. **Ferramentas:** Falstad, ngspice, Wokwi, FreeCAD.

## Módulo 2 — Circuitos dinâmicos e sistemas digitais

| Disciplina proposta | Conteúdo |
|---|---|
| Circuitos Elétricos II | RC, RL, RLC, fasores, impedância, transientes, potência AC, ressonância, filtros e amplificador operacional ideal |
| Eletrônica Digital I | Álgebra booleana, lógica combinatória, multiplexadores, somadores, mapas de Karnaugh |
| Mecânica II | Cinemática e dinâmica de corpos rígidos, energia, momento angular |
| Ciência dos Materiais II | Deformação, propriedades térmicas, elétricas e magnéticas |
| Microcontroladores II | Timers, interrupções, PWM, ADC, SPI e I²C |
| Métodos Numéricos I | Interpolação, integração numérica, resolução de sistemas lineares, Runge-Kutta |

**Referências USP:** 0323125, PCS3115, PME3200, PMT3200.

**Projeto:** multímetro digital virtual, conversão A/D, firmware e esquemático. **Ferramentas:** KiCad, ngspice, Logisim Evolution, Wokwi, C++.

## Módulo 3 — Eletrônica analógica e mecânica dos sólidos

| Disciplina proposta | Conteúdo |
|---|---|
| Física dos Semicondutores | Bandas de energia, dopagem, elétrons e lacunas, deriva, difusão, junção PN |
| Eletrônica Analógica I | Diodos, retificação, BJT, MOSFET, polarização e amplificação |
| Mecânica dos Sólidos I | Tração, compressão, tensão e deformação, elasticidade, flexão e torção |
| Termodinâmica I | Trabalho, calor, energia, propriedades e leis da termodinâmica |
| Eletrônica Digital II | Flip-flops, contadores, registradores, memória, máquinas de estados |
| Projeto de PCB I | Esquemático, footprints, trilhas, vias, planos de terra, ERC e DRC |

**Referências USP:** PSI3024, PMR3308, PME3210, PEF3202, PME3240, PCS3225. PCB é aprofundamento proposto.

**Projeto:** placa de aquisição de sinais com sensor, amplificação, filtro e ADC; resistência mecânica do gabinete. **Ferramentas:** KiCad, DEVSIM, ngspice, FreeCAD FEM, CalculiX.

## Módulo 4 — Arquitetura computacional e fenômenos de transporte

| Disciplina proposta | Conteúdo |
|---|---|
| Arquitetura de Computadores I | ISA, ALU, datapath, controle, memória e entrada/saída |
| Eletrônica Analógica II | Amplificadores operacionais reais, realimentação, filtros ativos e resposta em frequência |
| Mecânica dos Sólidos II | Elasticidade, flambagem, falhas e análise estrutural |
| Mecânica dos Fluidos I | Hidrostática, continuidade, Bernoulli, quantidade de movimento |
| Transferência de Calor | Condução, convecção, radiação e transitórios térmicos |
| HDL e FPGA I | Verilog/SystemVerilog, testbench, simulação, síntese e temporização básica |

**Referências USP:** PCS3612, PMR3308, PME3211, PME3230, PME3360, PCS3115.

**Projeto:** processador RISC-V simplificado em HDL; executar programas de teste e estudar alimentação e refrigeração. **Ferramentas:** Verilator, GTKWave, Yosys, Logisim, FreeCAD FEM.

## Módulo 5 — Máquinas, motores e processamento de sinais

| Disciplina proposta | Conteúdo |
|---|---|
| Conversão Eletromecânica | Transformadores, princípios de motores e geradores |
| Eletrônica de Potência | Conversores DC-DC, inversores, acionamentos e perdas |
| Elementos de Máquinas I | Eixos, rolamentos, engrenagens, fadiga e dimensionamento |
| Manufatura Mecânica | Usinagem, fundição, conformação, fabricação aditiva, CNC |
| Sinais e Sistemas | Fourier, Laplace, convolução, resposta impulsiva e frequência |
| Arquitetura de Computadores II | Pipeline, caches, barramentos e paralelismo |

**Referências USP:** PEA3399, PME3350, PMR3101, PTC3007, PCS3722.

**Projeto:** simular motor e controlador, transmissão, consumo e resposta dinâmica. **Ferramentas:** Elmer FEM (ou FEMM via Wine), ngspice, FreeCAD, Octave.

## Módulo 6 — Controle, vibrações e sistemas embarcados

| Disciplina proposta | Conteúdo |
|---|---|
| Sistemas Dinâmicos | Modelagem, espaço de estados, estabilidade e identificação |
| Controle I | PID, lugar das raízes, Bode, Nyquist |
| Vibrações Mecânicas | Oscilações, amortecimento, ressonância, análise modal |
| Elementos de Máquinas II | Transmissões, acoplamentos e mecanismos |
| Sistemas Embarcados | RTOS, concorrência, tempo real, consumo, comunicação e depuração |
| Instrumentação | Sensores, calibração, ruído, metrologia e incerteza |

**Referências USP:** PMR3302, PMR3404, PME3400, PME3351, PCS3848, PMR3408.

**Projeto:** pêndulo invertido; equações de movimento, eletrônica e controlador digital. **Ferramentas:** OpenModelica, Octave, MuJoCo, Renode, FreeCAD.

## Módulo 7 — Engenharia computacional e eletromagnetismo aplicado

| Disciplina proposta | Conteúdo |
|---|---|
| Eletromagnetismo Aplicado | Maxwell, ondas, linhas de transmissão, guias de onda |
| Projeto de PCB II | Integridade de sinal e alimentação, EMC, retorno de corrente, multicamadas |
| Mecânica dos Fluidos II | Navier–Stokes, viscosidade, regimes laminar e turbulento |
| Termodinâmica II | Ciclos térmicos, entropia, exergia e eficiência |
| Métodos Numéricos II | FEM, FDM, FVM, FDTD, estabilidade e convergência |
| Sistemas Operacionais | Processos, threads, memória virtual, arquivos e drivers |

**Referências USP:** linha de Sistemas Ópticos e de Micro-ondas do PPC 2027, PME3330, PME3341, PMR3401, PCS3746. PCB avançada e implementação FDTD são aprofundamentos propostos.

**Projeto:** FDTD em C++ e compute shaders, validado contra solução analítica e openEMS. **Ferramentas:** openEMS, OpenFOAM, Gmsh, Elmer, ParaView, OpenGL.

## Módulo 8 — Microeletrônica e computação avançada

| Disciplina proposta | Conteúdo |
|---|---|
| Eletrônica Integrada | CMOS, inversores, circuitos analógicos integrados, consumo |
| Projeto de Circuitos Integrados | Layout, síntese, temporização, verificação |
| HDL e FPGA II | Máquinas complexas, interfaces, processamento paralelo |
| Engenharia de Software | Requisitos, arquitetura, testes e confiabilidade |
| Redes | Protocolos, sistemas distribuídos, comunicação embarcada |
| Controle II | Controle discreto, observadores, controlabilidade e otimização |

**Referências USP:** Eletrônica Integrada e Projeto de Circuitos Lógicos Integrados (PPC 2027), PCS3213, PCS3614, PCS3724, PMR3409.

**Projeto:** acelerador digital para travessia de estruturas espaciais, como SVO; medir latência, throughput, área e consumo estimado. **Ferramentas:** Verilator, Yosys, OpenROAD, Magic, KLayout, ngspice.

## Módulo 9 — Mecatrônica, robótica e máquinas

| Disciplina proposta | Conteúdo |
|---|---|
| Robótica | Cinemática direta e inversa, jacobianos, dinâmica |
| Projeto de Máquinas | Dimensionamento, segurança, ergonomia e tolerâncias |
| Sistemas Fluidomecânicos | Bombas, compressores, hidráulica, pneumática |
| Inteligência Artificial | Estimação, classificação, aprendizado e planejamento |
| Processamento Digital de Sinais | FFT, filtros digitais, imagens e fusão sensorial |
| Automação Industrial | PLC, eventos discretos e redes industriais |

**Referências USP:** PMR3405, PMR3407, PMR3411, PMR3412, PME3472, PCS3838 e linhas de sinais e sistemas inteligentes do PPC 2027.

**Projeto:** braço robótico, estrutura, atuadores, eletrônica, firmware e algoritmos de movimento. **Ferramentas:** ROS 2, Gazebo, MuJoCo, FreeCAD, KiCad, OpenModelica.

## Módulo 10 — Integração e projeto final

| Disciplina proposta | Conteúdo |
|---|---|
| Engenharia de Sistemas | Requisitos, interfaces, verificação e validação |
| Projeto Multifísico | Integração mecânica, eletrônica, térmica e eletromagnética |
| Confiabilidade | Análise de riscos, falhas, redundância |
| Economia e Gestão | Custos, produção, viabilidade e projeto |
| Ética e Sustentabilidade | Segurança, responsabilidade e ciclo de vida |
| Projeto de Conclusão | Sistema completo, testes e documentação |

**Base USP:** projetos de formatura, projetos integradores, formação em gestão e disciplinas profissionais.

**Projeto final:** computador especializado, máquina CNC virtual, robô autônomo ou simulador multifísico. A escolha dependerá do interesse e dos recursos disponíveis.

## Pré-requisitos propostos

- Circuitos I → Circuitos II → Eletrônica analógica → Eletrônica integrada → Projeto de circuitos integrados.
- Eletromagnetismo + circuitos → linhas de transmissão → integridade de sinal/PCB avançada.
- Lógica digital I → lógica digital II → arquitetura básica → arquitetura avançada e HDL/FPGA.
- Arquitetura básica → sistemas operacionais e sistemas embarcados.
- Mecânica I → Mecânica II e sólidos I → sólidos II → elementos de máquinas e projeto de máquinas.
- Ciência dos materiais → seleção de materiais e manufatura.
- Termodinâmica I + fluidos I → calor, fluidos II e termodinâmica II.
- EDOs + sistemas e sinais → sistemas dinâmicos → Controle I → Controle II.
- Mecânica + controle + embarcados → robótica.
- Métodos numéricos I + EDPs + física → métodos numéricos II → FEM, FVM, FDTD e CFD.

## Critérios de conclusão

Cada módulo deve ter exercícios resolvidos, experimentos reproduzíveis, relatório contendo hipóteses, modelos e análise de erros, e projeto funcional simulado. As disciplinas em que já houver domínio podem ser abreviadas mediante diagnóstico. A validação física é necessária para adquirir competências que simulações não reproduzem integralmente.
