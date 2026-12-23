# Estudo Defensivo de Ransomware

Estudo educacional sobre o comportamento de ransomware, feito em laboratório
isolado (curso de cibersegurança da DIO, 2023), com foco em **detecção,
prevenção e recuperação** — não em uso ofensivo.

> Aviso: material exclusivamente educacional. Os scripts demonstram, em
> escala mínima e sobre um arquivo de teste, o conceito de criptografia e
> descriptografia com chave simétrica. Não execute fora de ambiente de
> laboratório isolado e nunca sobre dados reais.

## O que o estudo demonstra

- `encrypter.py` — criptografa o arquivo de teste `arquivo.txt`;
- `decrypter.py` — reverte a criptografia com a chave correta.

O objetivo é entender o mecanismo básico por trás do impacto de um
ransomware: sem a chave e sem backup íntegro, o dado cifrado não volta.

## Como um SOC detecta esse comportamento

- volume anormal de leitura e escrita de arquivos em curto intervalo;
- renomeação em massa e mudança de extensões;
- exclusão de cópias de sombra (shadow copies) e de backups locais;
- processos desconhecidos acessando compartilhamentos de rede;
- alertas de EDR/XDR sobre comportamento de criptografia.

## Prevenção e recuperação

- Backups 3-2-1, com cópia offline ou imutável, testados com restauração real;
- segmentação de rede e privilégio mínimo em compartilhamentos;
- EDR atualizado e regras de detecção para comportamento de ransomware;
- plano de resposta a incidentes ensaiado, com papéis e contatos definidos;
- conscientização contra phishing, vetor inicial frequente.

## Aprendizados

A defesa contra ransomware se decide antes do incidente: backup testado,
segmentação e detecção comportamental valem mais do que qualquer negociação
depois da criptografia. Para o time de SOC, o tempo entre o primeiro sinal
e o isolamento do host é o que limita o impacto.
