# Projeto: Simulação de Ataques de Força Bruta com Medusa e Kali Linux

## Sobre o projeto

Este projeto faz parte do desafio prático do bootcamp Santander - Cibersegurança do Zero à Prática, da Digital Innovation One (DIO).

O objetivo é estudar o funcionamento dos ataques de força bruta, compreender os riscos relacionados à autenticação e conhecer ferramentas utilizadas em auditorias de segurança, como Kali Linux e Medusa.

## Objetivos

- Compreender o conceito de ataque de força bruta.
- Conhecer a ferramenta Medusa e suas funcionalidades.
- Estudar os protocolos FTP, SMB e HTTP.
- Entender o funcionamento de ambientes vulneráveis de laboratório.
- Identificar riscos relacionados a senhas fracas.
- Conhecer medidas de prevenção e proteção.

## Ferramentas e tecnologias estudadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Distribuição Linux voltada à segurança da informação |
| Medusa | Ferramenta de auditoria de autenticação |
| VirtualBox | Virtualização de máquinas |
| Metasploitable 2 | Ambiente vulnerável para estudos |
| DVWA | Aplicação web vulnerável para treinamento |

## Conceitos estudados

### 1. Ataque de força bruta (Brute Force)

O ataque de força bruta é uma técnica utilizada para tentar descobrir credenciais de acesso por meio de diversas tentativas de combinações de senhas.

Esse tipo de ataque pode explorar contas que utilizam senhas fracas ou previsíveis.

**Como funciona:**

- O sistema possui uma etapa de autenticação.
- São realizadas diversas tentativas de combinações.
- O sistema verifica as credenciais apresentadas.
- As tentativas podem falhar ou identificar uma credencial válida.

**Principais riscos:**

- Acesso não autorizado.
- Comprometimento de informações.
- Bloqueio de contas.
- Sobrecarga de serviços.

**Medidas de prevenção:**
z
- Utilizar senhas fortes e exclusivas.
- Ativar autenticação multifator (MFA).
- Limitar tentativas de autenticação.
- Monitorar atividades suspeitas.

**Aprendizado:** Compreendi que ataques de força bruta exploram tentativas repetidas de autenticação e que medidas de proteção são fundamentais para reduzir esse risco.

### 2. Password Spraying

Password Spraying é uma técnica de tentativa de autenticação em que uma mesma senha, ou um pequeno conjunto de senhas, é testado em diferentes contas de usuários.

Diferentemente do Brute Force tradicional, que concentra várias tentativas em uma única conta, o Password Spraying distribui as tentativas entre várias contas.

**Principais riscos:**

- Comprometimento de contas com senhas fracas.
- Acesso não autorizado.
- Exposição de informações confidenciais.

**Medidas de prevenção:**

- Utilizar senhas fortes e exclusivas.
- Ativar autenticação multifator (MFA).
- Monitorar tentativas de login em diferentes contas.
- Implementar mecanismos de detecção de atividades suspeitas.

### 3. Enumeração

A enumeração é um processo de coleta de informações detalhadas sobre sistemas e redes. Ela permite identificar usuários, grupos, serviços, aplicações e recursos disponíveis.

**Exemplos de informações enumeradas:**

- Usuários e grupos.
- Serviços disponíveis.
- Aplicações instaladas.
- Compartilhamentos de rede.
- Informações sobre o sistema operacional.

**Importância na segurança da informação:**

A enumeração permite identificar informações que podem representar riscos à segurança de uma organização, auxiliando profissionais a reconhecer exposições e melhorar a proteção dos sistemas.
- FTP
- SMB
- HTTP
- Segurança de senhas
- Mitigação de ataques

## Desenvolvimento do projeto

Esta seção será atualizada durante o desenvolvimento, com a descrição do ambiente de laboratório, os estudos realizados, as observações e as evidências obtidas em ambiente controlado e autorizado.

## Medidas de prevenção

Algumas medidas importantes para reduzir os riscos de ataques contra autenticação:

- Utilizar senhas fortes e exclusivas.
- Ativar autenticação multifator (MFA).
- Implementar limites de tentativas de autenticação.
- Monitorar tentativas suspeitas de acesso.
- Desabilitar contas e serviços desnecessários.
- Manter sistemas e aplicações atualizados.

## Aprendizados

Esta seção será preenchida ao longo do projeto, registrando os conhecimentos adquiridos e as dificuldades encontradas durante os estudos.

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA](http://www.dvwa.co.uk/)
- [Nmap](https://nmap.org/book/)

---

**Projeto desenvolvido para fins educacionais, utilizando ambientes próprios e autorizados.**
