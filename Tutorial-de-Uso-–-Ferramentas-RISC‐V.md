= Tutorial de Uso – Ferramentas RISC-V
Tiago Almeida
:toc:
:toclevels: 3
:sectnums:
:icons: font
:source-highlighter: rouge

Este tutorial apresenta o uso **exclusivamente via linha de comando** das principais ferramentas RISC-V em ambiente Ubuntu Server:

* Spike RISC-V ISA Simulator 1.1.1-dev
* QEMU RISC-V (modo usuário)
* gem5 versão 25.1.0.0
* riscv64-linux-gnu-gcc (Ubuntu 9.4.0-1ubuntu1~20.04) 9.4.0

O foco é **compilação cruzada, simulação funcional e análise microarquitetural**, com exemplos práticos voltados a ensino e pesquisa.

== 1. Visão geral do fluxo de trabalho

O fluxo recomendado de uso das ferramentas é:

[source]
----
Código em C
   ↓
Compilação cruzada (riscv64-linux-gnu-gcc)
   ↓
Executável ELF RISC-V
   ↓
Teste funcional rápido
   └─ QEMU (emulação Linux)
   ↓
Validação semântica
   └─ Spike (nível ISA)
   ↓
Análise arquitetural
   └─ gem5 (pipeline, cache, memória)
----

Cada ferramenta atua em **um nível diferente de abstração**, sendo **complementares**.

== 2. Toolchain RISC-V Linux (riscv64-linux-gnu-gcc)

=== 2.1 Verificando a instalação

[source,bash]
----
riscv64-linux-gnu-gcc --version
----

Saída esperada (exemplo):

[source]
----
riscv64-linux-gnu-gcc (Ubuntu 9.4.0-1ubuntu1~20.04) 9.4.0
----

=== 2.2 Compilando um programa simples

Arquivo `hello.c`:

[source,c]
----
#include <stdio.h>

int main(void) {
    printf("Hello, RISC-V!\n");
    return 0;
}
----

Compilação básica:

[source,bash]
----
riscv64-linux-gnu-gcc hello.c -O2 -o hello
----

Verificando o binário:

[source,bash]
----
file hello
----

Resultado esperado:

[source]
----
ELF 64-bit LSB executable, UCB RISC-V
----

=== 2.3 Flags importantes de compilação

* `-O0`, `-O2`, `-O3` – nível de otimização
* `-march=rv64gc` – ISA explícita
* `-mabi=lp64d` – ABI
* `-static` – binário estático (recomendado para simulação)

Exemplo recomendado:

[source,bash]
----
riscv64-linux-gnu-gcc hello.c \
  -O2 \
  -march=rv64gc \
  -mabi=lp64d \
  -static \
  -o hello
----

== 3. QEMU – Emulação RISC-V via Linha de Comando

O QEMU fornece **emulação rápida de programas Linux RISC-V**, ideal para testes funcionais.

=== 3.1 Verificando o QEMU RISC-V

[source,bash]
----
qemu-riscv64 --version
----

=== 3.2 Executando binários RISC-V (modo usuário)

[source,bash]
----
qemu-riscv64 ./hello
----

Características:

* Executa binários Linux reais
* Muito rápido
* Usa syscalls do host

=== 3.3 Execução com sysroot explícito

[source,bash]
----
qemu-riscv64 \
  -L /usr/riscv64-linux-gnu \
  ./hello
----

Recomendado para binários dinamicamente ligados.

=== 3.4 Execução com tracing

[source,bash]
----
qemu-riscv64 \
  -d in_asm,cpu \
  ./hello
----

Permite observar:

* Instruções executadas
* Estados de registradores
* Exceções

== 4. Spike – RISC-V ISA Simulator

Spike é um simulador funcional da ISA RISC-V. Ele **não modela tempo**, caches ou pipeline.

=== 4.1 Verificando a versão

[source,bash]
----
spike -v
----

=== 4.2 Executando um programa com OpenSBI

[source,bash]
----
spike \
  /opt/opensbi/firmware/fw_jump.elf \
  hello
----

Saída esperada:

[source]
----
Hello, RISC-V!
----

=== 4.3 Opções úteis do Spike

* `-l` – log de instruções
* `-d` – modo de depuração interativo
* `--isa=` – define a ISA

Exemplo:

[source,bash]
----
spike -l /opt/opensbi/firmware/fw_jump.elf hello
----

=== 4.4 Uso típico em ensino

* Validação de corretude
* Observação da execução de instruções
* Comparação de código gerado pelo compilador

== 5. gem5 – Simulador Microarquitetural

O gem5 permite simulações detalhadas de **pipeline, caches, memória e multicore**.

=== 5.1 Verificando a instalação

[source,bash]
----
gem5 --version
----

=== 5.2 Execução básica (modo Syscall Emulation)

[source,bash]
----
gem5 \
  configs/example/se.py \
  --cmd=hello
----

Resultados gerados em `m5out/`:

* `stats.txt`
* `config.ini`
* `config.json`

=== 5.3 Parâmetros principais de simulação

==== Tipos de CPU

* `AtomicSimpleCPU` – funcional, muito rápido
* `TimingSimpleCPU` – latência simples
* `MinorCPU` – pipeline in-order detalhado
* `O3CPU` – pipeline out-of-order

[source,bash]
----
--cpu-type=MinorCPU
----

==== Número de núcleos

[source,bash]
----
--num-cpus=4
----

==== Caches

[source,bash]
----
--caches
--l2cache
--l1i_size=32kB
--l1d_size=32kB
--l2_size=256kB
--l1i_assoc=2
--l1d_assoc=2
--l2_assoc=8
----

==== Memória principal

[source,bash]
----
--mem-type=DDR4_2400_8x8
--mem-size=1GB
----

==== Frequência de clock

[source,bash]
----
--cpu-clock=2GHz
--sys-clock=1GHz
----

=== 5.4 Exemplo completo de simulação

[source,bash]
----
gem5 \
  configs/example/se.py \
  --cpu-type=MinorCPU \
  --caches \
  --l2cache \
  --l1i_size=32kB \
  --l1d_size=32kB \
  --l2_size=256kB \
  --cpu-clock=2GHz \
  --cmd=hello
----

== 6. Análise passo a passo do arquivo stats.txt

O arquivo `stats.txt` contém **todas as métricas da simulação**.

=== 6.1 Abrindo o arquivo

[source,bash]
----
less m5out/stats.txt
----

Formato geral:

[source]
----
nome_da_metrica    valor    # descrição
----

=== 6.2 Tempo de simulação

[source]
----
simSeconds   0.002134
simTicks     2134000000
----

* `simSeconds`: tempo simulado
* `simTicks`: ciclos simulados

=== 6.3 Métricas de CPU

[source]
----
system.cpu.numCycles   2134
system.cpu.numInsts    487
----

Cálculo de IPC:

[source]
----
IPC = numInsts / numCycles
----

=== 6.4 Cache de instruções

[source]
----
system.cpu.icache.overall_hits
system.cpu.icache.overall_misses
system.cpu.icache.overall_miss_rate
----

=== 6.5 Cache de dados

[source]
----
system.cpu.dcache.overall_hits
system.cpu.dcache.overall_misses
system.cpu.dcache.overall_miss_rate
----

=== 6.6 Branch prediction

[source]
----
system.cpu.branchPred.condCorrect
system.cpu.branchPred.condIncorrect
----

Permite avaliar impacto de desvios no pipeline.

=== 6.7 Comparação entre execuções

[source,bash]
----
cp -r m5out m5out_minor_l2
diff m5out_minor_l2/stats.txt m5out_simple/stats.txt
----

== 7. Comparação entre ferramentas

[cols="1,1,1"]
|===
| Ferramenta | Nível | Objetivo

| Spike
| ISA
| Correção funcional

| QEMU
| Sistema
| Execução rápida

| gem5
| Microarquitetura
| Análise de desempenho
|===

== 8. Estrutura recomendada de diretórios

[source]
----
experimentos/
 ├─ src/
 ├─ bin/
 ├─ qemu/
 ├─ spike/
 └─ gem5/
     └─ m5out/
----
