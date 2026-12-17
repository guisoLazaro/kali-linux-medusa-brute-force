# kali-linux-medusa-brute-force
Desafio de projeto
# 🔐 Simulação de Ataques de Força Bruta com Kali Linux e Medusa

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático da **Digital Innovation One (DIO)**, com o objetivo de estudar e compreender ataques de força bruta (*Brute Force*) e técnicas de *Password Spraying*, utilizando ferramentas de segurança ofensiva em um ambiente controlado.

A proposta consiste na utilização do Kali Linux e da ferramenta Medusa para simular tentativas de autenticação contra serviços vulneráveis, identificando possíveis falhas nos mecanismos de autenticação e compreendendo a importância da implementação de políticas de segurança.

Os cenários abordados incluem serviços FTP, autenticação em aplicações Web por meio do DVWA e autenticação SMB em ambientes Windows/Linux vulneráveis.

Todos os testes descritos neste projeto devem ser realizados exclusivamente em ambientes próprios, isolados e autorizados, sem qualquer interação com sistemas de terceiros.

---

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramenta Medusa e suas funcionalidades.
- Configurar um laboratório de segurança utilizando máquinas virtuais.
- Simular tentativas de autenticação em serviços FTP.
- Compreender a automação de tentativas de autenticação em formulários Web.
- Estudar a técnica de Password Spraying em serviços SMB.
- Identificar riscos relacionados ao uso de senhas fracas.
- Analisar mecanismos de proteção e prevenção contra ataques de autenticação.
- Documentar procedimentos técnicos e boas práticas de segurança da informação.

---

## 🖥️ 1. Preparação do Ambiente

Para a realização dos testes, foi proposta a criação de um laboratório virtual utilizando o Oracle VirtualBox.

O ambiente é composto por duas máquinas virtuais principais:

| Máquina | Sistema | Finalidade |
|---|---|---|
| Máquina atacante | Kali Linux | Executar ferramentas de auditoria e testes de autenticação. |
| Máquina alvo | Metasploitable 2 | Disponibilizar serviços vulneráveis para simulação. |

O DVWA (Damn Vulnerable Web Application) também será utilizado como aplicação Web vulnerável para estudar falhas de autenticação.

### 1.1 Ferramentas utilizadas

**Kali Linux**

Distribuição Linux voltada para testes de invasão, auditoria de segurança e análise de vulnerabilidades.

Site oficial: https://www.kali.org/

**Medusa**

Ferramenta de auditoria de autenticação que permite realizar testes de força bruta contra diferentes serviços de rede, utilizando listas de usuários e senhas.

Documentação: http://www.foofus.net/jmk/medusa/medusa.html

**Metasploitable 2**

Máquina virtual intencionalmente vulnerável, desenvolvida para estudos de segurança ofensiva e testes de invasão em laboratório.

**DVWA**

Aplicação Web propositalmente vulnerável, utilizada para estudar vulnerabilidades comuns em aplicações Web, incluindo falhas de autenticação.

Site: http://www.dvwa.co.uk/

**Nmap**

Ferramenta utilizada para descoberta de hosts, identificação de portas abertas e reconhecimento de serviços de rede.

Documentação: https://nmap.org/book/

---

## 🌐 2. Configuração da Rede Virtual

Para garantir o isolamento do laboratório, recomenda-se configurar as interfaces de rede das máquinas virtuais utilizando uma rede Host-Only no VirtualBox.

Essa configuração permite que as máquinas virtuais se comuniquem entre si e com o host, sem expor diretamente os serviços vulneráveis à rede externa.

### Exemplo de endereçamento IP

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.10 |
| Metasploitable 2 | 192.168.56.20 |

*Os endereços apresentados são exemplos e podem ser adaptados à configuração da rede virtual.*

### Verificação da conectividade

No Kali Linux, verificar o endereço IP:

```bash
ip addr
```

Testar a comunicação com a máquina vulnerável:

```bash
ping -c 4 192.168.56.20
```

Caso haja resposta, existe conectividade entre as máquinas.

### Identificação dos serviços disponíveis

Utilizar o Nmap para identificar as portas abertas no equipamento de destino:

```bash
nmap -sV 192.168.56.20
```

O parâmetro `-sV` permite identificar versões dos serviços encontrados.

Essa etapa é importante para reconhecer quais serviços estão disponíveis e quais poderão ser utilizados nos testes controlados.

---

## 🔍 3. Preparação do Kali Linux e Medusa

Antes de iniciar os testes, é necessário verificar se a ferramenta Medusa está instalada.

### Verificação da instalação

```bash
medusa -h
```

Caso não esteja instalada, realizar a instalação:

```bash
sudo apt update
sudo apt install medusa -y
```

Verificar os módulos disponíveis:

```bash
medusa -d
```

Esse comando apresenta os módulos disponíveis para os diferentes protocolos de autenticação.

### Criação de Wordlists

Wordlists são arquivos que armazenam possíveis nomes de usuários e senhas utilizados durante os testes.

Para este laboratório, serão utilizadas listas pequenas e controladas, evitando um volume excessivo de tentativas.

Criar um diretório para armazenar os arquivos:

```bash
mkdir -p ~/laboratorio-medusa/wordlists
cd ~/laboratorio-medusa/wordlists
```

Criar uma lista de usuários:

```bash
nano usuarios.txt
```

Exemplo:

```text
admin
msfadmin
user
ftp
```

Criar uma lista de senhas:

```bash
nano senhas.txt
```

Exemplo:

```text
123456
admin
password
msfadmin
```

Essas listas são exclusivamente ilustrativas e destinadas ao laboratório vulnerável.

---

## 📂 4. Teste de Força Bruta em FTP

O protocolo FTP (File Transfer Protocol) é utilizado para transferência de arquivos entre computadores.

Um dos riscos relacionados ao serviço é a utilização de credenciais fracas ou configurações inadequadas de autenticação.

Neste cenário, o objetivo é compreender como ferramentas automatizadas podem testar combinações de usuários e senhas contra um serviço FTP.

### 4.1 Identificação do serviço FTP

Utilizar o Nmap para verificar se a porta 21 está disponível:

```bash
nmap -p 21 -sV 192.168.56.20
```

### 4.2 Simulação com Medusa

Utilizar a ferramenta Medusa com uma lista controlada de usuários e senhas:

```bash
medusa -h 192.168.56.20 -U usuarios.txt -P senhas.txt -M ftp
```

Descrição dos parâmetros:

| Parâmetro | Descrição |
|---|---|
| `-h` | Define o endereço IP do equipamento alvo. |
| `-U` | Informa o arquivo contendo os usuários. |
| `-P` | Informa o arquivo contendo as senhas. |
| `-M` | Define o módulo utilizado, neste caso FTP. |

### 4.3 Análise do cenário

O teste permite observar como credenciais previsíveis podem comprometer a segurança de um serviço FTP.

Quando uma combinação válida é identificada, significa que o serviço aceita a autenticação utilizando aquela credencial.

**Principais riscos identificados:**

- Utilização de senhas simples.
- Ausência de mecanismos de bloqueio de tentativas.
- Exposição de credenciais em conexões FTP sem criptografia.
- Falta de monitoramento das tentativas de autenticação.

---

## 🌍 5. Teste de Autenticação em Aplicação Web (DVWA)

O DVWA é uma aplicação Web desenvolvida para permitir estudos práticos sobre vulnerabilidades comuns em aplicações Web.

Neste cenário, o objetivo é compreender como formulários de autenticação podem ser submetidos a tentativas automatizadas de acesso.

### 5.1 Preparação do DVWA

O DVWA deverá estar instalado e acessível dentro do laboratório.

Após iniciar a aplicação:

1. Acessar o endereço IP do servidor pelo navegador do Kali Linux.
2. Entrar na interface do DVWA.
3. Configurar o nível de segurança da aplicação para Low.
4. Acessar a funcionalidade de autenticação por formulário.
5. Identificar os campos utilizados para usuário e senha.
6. Observar como a aplicação responde às tentativas de autenticação.

### 5.2 Automação das tentativas

A automação de formulários Web exige a identificação de alguns parâmetros:

- Endereço da aplicação.
- Método HTTP utilizado (GET ou POST).
- Nome dos campos de usuário e senha.
- Token de segurança, quando existente.
- Mensagem retornada em caso de falha.
- Condição que identifica uma autenticação bem-sucedida.

O Medusa possui módulos para diferentes serviços e aplicações. A disponibilidade e os parâmetros específicos do módulo Web devem ser verificados na instalação utilizada.

Consultar os módulos:

```bash
medusa -d
```

Consultar a ajuda do módulo disponível:

```bash
medusa -M http -q
```

A estrutura geral de uma execução depende dos parâmetros aceitos pelo módulo e do comportamento do formulário.

O teste deve utilizar exclusivamente contas e credenciais criadas para o DVWA.

### 5.3 Análise do cenário

Esse cenário demonstra que aplicações Web com mecanismos de autenticação inadequados podem estar sujeitas a tentativas automatizadas de acesso.

**Possíveis vulnerabilidades:**

- Ausência de limitação de tentativas.
- Senhas previsíveis.
- Falta de mecanismos contra automação.
- Ausência de autenticação multifator.
- Mensagens de erro que facilitam a identificação de usuários válidos.
- Falta de proteção adequada contra ataques automatizados.

---

## 🖧 6. Password Spraying em SMB

O protocolo SMB (Server Message Block) é utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes Windows.

O Password Spraying é uma técnica na qual uma mesma senha é testada contra diferentes contas de usuário.

Diferentemente do ataque de força bruta tradicional, que pode testar diversas senhas contra uma única conta, o Password Spraying distribui as tentativas entre várias contas.

Essa abordagem busca identificar contas que utilizam senhas fracas, evitando a concentração de tentativas em um único usuário.

### 6.1 Identificação do serviço SMB

Verificar as portas utilizadas pelo serviço:

```bash
nmap -p 139,445 -sV 192.168.56.20
```

### 6.2 Enumeração de usuários

A enumeração de usuários consiste em identificar quais contas existem em determinado serviço ou sistema.

Em ambientes de laboratório, podem ser utilizadas ferramentas de reconhecimento e os recursos disponibilizados pelo próprio sistema vulnerável.

A enumeração deve ser realizada somente em contas e serviços sob autorização.

### 6.3 Preparação da lista de usuários

Criar uma lista com os usuários de teste:

```bash
nano usuarios-smb.txt
```

Exemplo:

```text
user1
user2
user3
admin
```

Criar uma lista com uma senha controlada:

```bash
nano senha-smb.txt
```

Exemplo:

```text
SenhaLab2026!
```

### 6.4 Simulação de Password Spraying

Após identificar o módulo SMBNT disponível no Medusa, consultar seus parâmetros:

```bash
medusa -M smbnt -q
```

A estrutura de execução para uma senha contra múltiplos usuários é:

```bash
medusa -h 192.168.56.20 -U usuarios-smb.txt -p "SenhaLab2026!" -M smbnt
```

Descrição dos parâmetros:

| Parâmetro | Descrição |
|---|---|
| `-h` | Endereço IP do servidor. |
| `-U` | Arquivo contendo os usuários. |
| `-p` | Senha utilizada nas tentativas. |
| `-M` | Módulo de autenticação SMBNT. |

A compatibilidade do módulo depende da versão instalada e da configuração do serviço SMB no equipamento de laboratório.

### 6.5 Análise do cenário

O Password Spraying demonstra como a reutilização de senhas simples em diferentes contas pode representar um risco significativo para a infraestrutura.

Em ambientes corporativos, esse tipo de ataque pode comprometer contas de usuários e, dependendo das permissões, permitir acesso indevido a recursos compartilhados.

**Principais riscos:**

- Senhas iguais ou semelhantes entre usuários.
- Ausência de autenticação multifator.
- Falta de monitoramento de autenticações.
- Contas antigas ou desativadas ainda habilitadas.
- Permissões excessivas em compartilhamentos de rede.
- Políticas de bloqueio e proteção inadequadas.

---

## 🛡️ 7. Medidas de Prevenção e Mitigação

A realização dos cenários demonstra a importância de implementar mecanismos de proteção contra ataques de autenticação.

As seguintes medidas são recomendadas:

### 7.1 Política de senhas fortes

Implementar políticas que exijam:

- Senhas com tamanho mínimo adequado.
- Combinação de diferentes tipos de caracteres.
- Proibição de senhas comuns e facilmente previsíveis.
- Bloqueio de senhas comprometidas ou conhecidas.
- Utilização de senhas exclusivas para cada serviço.

### 7.2 Autenticação multifator (MFA)

Implementar autenticação multifator sempre que possível.

O MFA adiciona uma camada de proteção, exigindo uma segunda forma de validação além da senha.

### 7.3 Limitação de tentativas de autenticação

Configurar mecanismos que limitem tentativas consecutivas de autenticação.

Isso reduz a possibilidade de ataques automatizados e dificulta a descoberta de credenciais.

É importante configurar bloqueios de maneira equilibrada para evitar que um atacante provoque indisponibilidade por meio do bloqueio de contas legítimas.

### 7.4 Monitoramento e auditoria

Monitorar eventos de autenticação, principalmente:

- Falhas consecutivas de login.
- Tentativas de acesso em diversas contas.
- Autenticações realizadas em horários incomuns.
- Acessos provenientes de endereços IP desconhecidos.
- Tentativas de autenticação em serviços desnecessários.

Em ambientes Windows, os logs de segurança do Event Viewer podem auxiliar na identificação de tentativas suspeitas.

### 7.5 Proteção do FTP

- Substituir FTP convencional por SFTP ou FTPS.
- Desabilitar contas desnecessárias.
- Restringir o acesso por endereço IP.
- Utilizar senhas fortes.
- Monitorar tentativas de autenticação.

### 7.6 Proteção de aplicações Web

- Implementar mecanismos de limitação de requisições.
- Utilizar CAPTCHA quando apropriado.
- Implementar MFA.
- Proteger sessões e tokens de autenticação.
- Utilizar HTTPS.
- Registrar tentativas de autenticação.
- Evitar mensagens de erro que revelem informações sobre contas existentes.

### 7.7 Proteção do SMB e Active Directory

- Desabilitar versões inseguras do SMB, especialmente SMBv1.
- Utilizar políticas de senhas fortes no Active Directory.
- Implementar políticas de proteção contra senhas comuns.
- Restringir o acesso às portas 139 e 445.
- Utilizar segmentação de rede.
- Aplicar o princípio do menor privilégio.
- Monitorar falhas de autenticação.
- Avaliar a implementação de mecanismos de proteção contra Password Spraying.

---

## 📊 8. Comparação dos Ataques

| Característica | Brute Force | Password Spraying |
|---|---|---|
| Estratégia | Testa diversas senhas em uma conta. | Testa uma senha em várias contas. |
| Objetivo | Descobrir uma combinação válida. | Identificar usuários que utilizam uma senha previsível. |
| Principal risco | Comprometimento de uma conta. | Comprometimento de múltiplas contas. |
| Prevenção | Limitação de tentativas e senhas fortes. | MFA, monitoramento e proteção contra senhas comuns. |

### Diferença entre os cenários

O ataque de força bruta tradicional concentra as tentativas em uma conta, utilizando diferentes combinações de senhas.

Já o Password Spraying utiliza uma senha por vez em diversas contas, buscando reduzir a possibilidade de acionar mecanismos de bloqueio associados a tentativas consecutivas em um único usuário.

Ambas as técnicas demonstram a importância de políticas de autenticação bem implementadas.

---

## 📝 9. Resultados e Considerações Técnicas

Os cenários apresentados permitem compreender como ferramentas de auditoria podem ser utilizadas para identificar fragilidades em mecanismos de autenticação.

A utilização do Medusa demonstra a possibilidade de automatizar testes contra diferentes protocolos, enquanto o Nmap auxilia no reconhecimento dos serviços disponíveis no ambiente.

O estudo também evidencia que a segurança de uma infraestrutura não depende exclusivamente da complexidade das senhas, mas de um conjunto de mecanismos de proteção, monitoramento e controle de acesso.

### Pontos de aprendizado

- A importância do isolamento de ambientes de testes.
- O funcionamento de ferramentas de auditoria de autenticação.
- A utilização de wordlists em testes controlados.
- As diferenças entre Brute Force e Password Spraying.
- Os riscos associados a serviços FTP e SMB.
- As vulnerabilidades presentes em aplicações Web.
- A importância de políticas de segurança e monitoramento contínuo.

---

## 📚 10. Referências e Documentação

Materiais utilizados como referência para o desenvolvimento deste projeto:

- [Kali Linux - Site Oficial](https://www.kali.org/)
- [Medusa - Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA - Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Metasploitable 2 - Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Nmap - Documentação Oficial](https://nmap.org/book/)
- [VirtualBox - Documentação Oficial](https://www.virtualbox.org/wiki/Documentation)
- [GitHub - Documentação](https://docs.github.com/pt)
- [DIO - Digital Innovation One](https://www.dio.me/)

---

## ⚖️ 11. Considerações sobre Segurança e Ética

Este projeto possui finalidade exclusivamente educacional e foi estruturado para demonstrar conceitos de segurança ofensiva e defensiva.

Os testes de força bruta e Password Spraying devem ser realizados somente em máquinas virtuais próprias ou em ambientes nos quais exista autorização expressa para auditoria.

A utilização dessas técnicas contra sistemas, servidores, aplicações ou contas de terceiros sem autorização pode configurar atividade ilegal e causar danos à infraestrutura.

O conhecimento em segurança ofensiva deve ser utilizado de forma ética, responsável e direcionado à identificação e correção de vulnerabilidades.

---

## 👨‍💻 Conclusão

O desenvolvimento deste projeto proporciona uma compreensão prática dos riscos relacionados à autenticação e da importância de proteger serviços de rede contra tentativas automatizadas de acesso.

A utilização do Kali Linux, Medusa, Nmap, Metasploitable 2 e DVWA permite estudar diferentes cenários de segurança, desde serviços tradicionais de transferência de arquivos até aplicações Web e compartilhamentos de rede.

Mais do que compreender como os ataques funcionam, o principal aprendizado está na capacidade de identificar vulnerabilidades, avaliar riscos e propor medidas eficazes de mitigação.

A segurança da informação exige acompanhamento contínuo, atualização de sistemas, políticas adequadas de autenticação e monitoramento constante da infraestrutura.

**Projeto desenvolvido para fins educacionais como parte do desafio da Digital Innovation One (DIO).**
