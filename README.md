# Ataque de Força Bruta de Senhas com Medusa e Kali Linux

Esse é o meu projeto do Bootcamp **Santander - Cibersegurança do Zero à
Prática**, da [DIO](https://www.dio.me/).
A proposta era estudar como funcionam ataques de força bruta em serviços de
rede — FTP, formulário web (DVWA) e SMB — usando o Medusa no Kali Linux, num
laboratório isolado, e entender como se defender disso.

> **Status dessa entrega: estudo teórico/documentado, não execução real.**
> Não foi possível rodar os ataques nos ambientes montados na máquina
> atual (Kali + Metasploitable2/DVWA), então nada aqui foi executado de
> fato — os comandos abaixo são o resultado do meu estudo da sintaxe real
> do Medusa na documentação oficial, não prints de um ataque acontecendo.
> O próprio enunciado deixa esse formato valendo: *"você pode [...] apenas
> documentar em detalhes o que aprendeu, com estudos, reflexões e exemplos
> de código"*. Assim que o ambiente estiver pronto, volto aqui pra rodar
> os ataques e trocar isso por prints reais (ver [Próximos
> passos](#próximos-passos)).

## 📋 Índice

- [Objetivo](#objetivo)
- [O que é um ataque de força bruta?](#o-que-é-um-ataque-de-força-bruta)
- [Ambiente planejado](#ambiente-planejado)
- [Ferramentas](#ferramentas)
- [Cenário 1 — FTP](#cenário-1--força-bruta-em-ftp)
- [Cenário 2 — DVWA (formulário web)](#cenário-2--automação-em-formulário-web-dvwa)
- [Cenário 3 — SMB (password spraying)](#cenário-3--password-spraying-em-smb)
- [Wordlists](#wordlists)
- [Mitigações e defesa](#mitigações-e-defesa)
- [Reflexões](#reflexões)
- [Próximos passos](#próximos-passos)
- [Aviso legal](#aviso-legal)

## Objetivo

Queria entender de verdade como funciona um ataque de força bruta contra
diferentes serviços — FTP, formulário web e SMB — usando o Medusa no Kali
Linux. E mais importante que o ataque em si: entender **como defender** um
sistema disso, porque no fim é isso que importa no dia a dia.

## O que é um ataque de força bruta?

É uma técnica de tentativa e erro: o atacante testa várias combinações de
usuário/senha até encontrar uma válida. Existem variações importantes:

- **Força bruta clássica**: muitas senhas testadas contra **um** usuário.
- **Dictionary attack (ataque de dicionário)**: em vez de combinações
  aleatórias, usa uma lista ("wordlist") de senhas comuns/vazadas —
  muito mais eficiente, pois pessoas reais tendem a repetir senhas fracas.
- **Password spraying**: o inverso do clássico — testa **poucas** senhas
  (1 ou 2, bem prováveis) contra **muitos** usuários. É mais discreto porque
  não dispara bloqueios de conta por excesso de tentativas no mesmo usuário.

## Ambiente planejado

| Componente | Função | Observação |
|---|---|---|
| VirtualBox / VMware | Hipervisor | Virtualização das máquinas |
| Kali Linux | Máquina atacante | Já instalado (distro baseada em Kali) |
| Metasploitable2 | Máquina alvo vulnerável | Traz FTP, SMB e outros serviços propositalmente inseguros |
| DVWA (Damn Vulnerable Web Application) | Alvo web | Roda sobre o Metasploitable2 ou outra VM com LAMP |
| Rede **Host-Only** | Isolamento | Garante que o ataque nunca saia para a rede real/Internet |

**Por que rede host-only?** Ela cria uma rede virtual que só existe entre o
host e as VMs, sem saída para a internet ou para a rede do roteador. Isso é
essencial em qualquer laboratório de pentest: garante que os "ataques" nunca
atinjam máquinas de terceiros por engano.

## Ferramentas

- **Medusa** — ferramenta de força bruta paralela, suporta dezenas de
  protocolos (FTP, SSH, SMB, HTTP, MySQL, etc.).
- **enum4linux / smbclient** — enumeração de usuários e recursos SMB.
- **Metasploitable2** — VM Linux intencionalmente vulnerável, usada só para
  estudo (projeto oficial da Rapid7/Offensive Security).
- **DVWA** — aplicação web PHP/MySQL propositalmente cheia de
  vulnerabilidades (SQLi, XSS, brute force, etc.), com níveis de segurança
  ajustáveis (low/medium/high) para progressão de aprendizado.

## Cenário 1 — Força bruta em FTP

O FTP do Metasploitable2 roda uma versão (vsftpd 2.3.4) conhecida por falhas,
além de aceitar credenciais fracas por padrão. O ataque testa combinações de
usuário/senha das wordlists até achar uma válida.

```bash
medusa -h <IP_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t4 -f
```

- `-h` endereço do alvo
- `-U` / `-P` wordlists de usuário e senha
- `-M ftp` módulo do protocolo
- `-t4` 4 tentativas simultâneas (não exagerar — além de ruidoso, pode
  derrubar serviços frágeis)
- `-f` encerra assim que acha a primeira credencial válida

Comandos completos e comentados em
[`scripts/comandos-medusa.sh`](scripts/comandos-medusa.sh).

## Cenário 2 — Automação em formulário web (DVWA)

O módulo `web-form` do Medusa simula o preenchimento do formulário de login
do DVWA repetidamente. Ele precisa de três informações extraídas do HTML da
página de login:

1. A URL do endpoint de login (`/dvwa/login.php`)
2. Os nomes dos campos do formulário (`username`, `password`, `Login`)
3. Um texto que só aparece quando o login **falha** (`Login failed`), para o
   Medusa distinguir sucesso de erro

```bash
medusa -h <IP_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -t4 -f
```

> No nível de segurança "high" do DVWA, o login exige token **CSRF**, o que
> quebra automaticamente ataques simples de replay de formulário — essa é,
> inclusive, uma das mitigações naturais contra esse tipo de automação.

## Cenário 3 — Password spraying em SMB

1. **Enumerar usuários reais** do serviço SMB antes de atacar (evita gastar
   tempo com usuários que não existem):

```bash
enum4linux -U <IP_ALVO>
```

2. **Testar poucas senhas prováveis contra todos os usuários enumerados**
   (ao invés de muitas senhas contra um só usuário):

```bash
medusa -h <IP_ALVO> -U usuarios_smb.txt -p "123456" -M smbnt -t4
```

Essa técnica é mais usada em ataques reais porque não aciona políticas de
"bloqueio após N tentativas erradas" vinculadas a uma única conta.

## Wordlists

Pasta [`wordlists/`](wordlists/):

- [`usuarios.txt`](wordlists/usuarios.txt) — nomes de usuário comuns e o
  usuário padrão conhecido do Metasploitable2 (`msfadmin`)
- [`senhas.txt`](wordlists/senhas.txt) — senhas fracas/comuns usadas em
  testes didáticos (nunca usar wordlists assim em sistemas reais — são
  propositalmente triviais, só para fins de estudo)

## Mitigações e defesa

| Ataque | Mitigação |
|---|---|
| Força bruta em FTP | Desativar FTP anônimo; preferir SFTP/FTPS; bloqueio de IP após N falhas (ex: `fail2ban`) |
| Automação em formulário web | CAPTCHA, rate-limiting, token CSRF, bloqueio progressivo (delay crescente), MFA |
| Password spraying em SMB | Política de senha forte, MFA, monitoramento de tentativas distribuídas (SIEM), desativar SMBv1 |
| Geral | Autenticação multifator, segmentação de rede, logs e alertas, nunca expor serviços administrativos diretamente à internet |

## Reflexões

Estudando isso, umas coisas ficaram bem claras pra mim:

- Uma senha fraca + nenhum bloqueio de tentativas = qualquer wordlist básica
  derruba a conta em minutos. Não tem mistério, é basicamente isso.
- O "password spraying" me chamou atenção porque mostra que só bloquear
  conta depois de X tentativas erradas não resolve — dá pra testar poucas
  senhas óbvias em um monte de usuário diferente e passar batido do
  lockout. Ou seja, quem defende precisa olhar o padrão (muitos usuários,
  poucas senhas, mesmo IP/horário), não só contar erro por conta.
- E uma coisa boa de aprender nesses ambientes de propósito vulneráveis
  (Metasploitable2, DVWA): dá pra treinar ataque de verdade sem risco
  nenhum pra ninguém, porque é tudo isolado.

## Próximos passos

- [ ] Montar VMs reais (Kali + Metasploitable2 + DVWA) em rede host-only
- [ ] Executar os três cenários de verdade e capturar evidências em `/images`
- [ ] Validar o acesso obtido (login bem-sucedido) e documentar o tempo de
      cada ataque
- [ ] Testar uma mitigação (ex: `fail2ban`) e demonstrar o ataque sendo bloqueado

## Aviso legal

Este material é **estritamente educacional**. Os testes descritos aqui devem
ser executados **somente** em ambientes próprios, isolados (rede host-only) e
criados especificamente para fins de estudo (Metasploitable2, DVWA). Realizar
ataques de força bruta contra sistemas de terceiros sem autorização expressa é
crime (no Brasil, pode se enquadrar na Lei 12.737/2012 — "Lei Carolina
Dieckmann" — e no Marco Civil da Internet).
