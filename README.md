# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

>  **Aviso:** Todos os testes descritos neste projeto foram realizados em um ambiente local e isolado, utilizando máquinas virtuais no VirtualBox, com finalidade exclusivamente educacional. Nunca execute esse tipo de teste em sistemas sem autorização.

---

## 1. Introdução

O objetivo deste projeto é colocar em prática o que estou estudando sobre Segurança da Informação, simulando ataques de força bruta em um ambiente controlado e aprendendo também como se proteger deles.

De forma simples, um ataque de **força bruta** acontece quando alguém tenta descobrir um usuário e uma senha testando várias combinações até encontrar as credenciais corretas. Quando esse processo é automatizado por uma ferramenta, as tentativas podem acontecer muito mais rapidamente, principalmente quando o sistema utiliza senhas fracas ou padrões.

Para realizar os testes de forma segura, foi montado um ambiente com duas máquinas virtuais, configuradas para se comunicar em uma rede isolada. Foram estudados três cenários diferentes: **FTP, formulário web (DVWA) e SMB**.

---

## 2. Ferramentas utilizadas

- **VirtualBox:** programa utilizado para criar e executar máquinas virtuais no computador.
- **Kali Linux:** sistema operacional voltado para testes de segurança, que possui diversas ferramentas utilizadas em auditorias.
- **Medusa:** ferramenta de linha de comando que automatiza tentativas de autenticação utilizando listas de usuários e senhas (*wordlists*).
- **Metasploitable 2:** máquina virtual criada propositalmente com vulnerabilidades para fins de estudo. Ela possui serviços como FTP e SMB disponíveis para testes.
- **DVWA (Damn Vulnerable Web Application):** aplicação web propositalmente vulnerável, utilizada para praticar testes de segurança em páginas de login e outros recursos web.

---

## 3. Configuração do ambiente

Foram utilizadas duas máquinas virtuais no VirtualBox:

1. **Kali Linux:** máquina utilizada para executar os comandos e as ferramentas de teste.
2. **Metasploitable 2:** máquina utilizada como alvo dos testes, disponibilizando serviços vulneráveis como FTP e SMB.

As máquinas foram configuradas utilizando uma rede do tipo **Host-Only**, que permite a comunicação entre o computador hospedeiro e as máquinas virtuais, mantendo o ambiente separado da rede externa.

Exemplo dos IPs utilizados no laboratório:

- **Kali Linux:** `192.168.56.101`
- **Metasploitable 2:** `192.168.56.102`

Os endereços podem variar dependendo da configuração da rede. Para verificá-los, é possível utilizar o comando `ip a` no Kali Linux e `ifconfig` no Metasploitable 2.

Antes de iniciar os testes, foi realizado um teste de conectividade utilizando o comando `ping`, para verificar se as máquinas conseguiam se comunicar.

Também foram preparadas duas listas simples (*wordlists*) para os testes:

- `usuarios.txt`: contendo nomes de usuários, como `admin`, `user`, `msfadmin`, `root` e `teste`.
- `senhas.txt`: contendo senhas comuns, como `123456`, `admin`, `password`, `msfadmin` e `senha123`.

---

## 4. Testes realizados

### 4.1. Teste de força bruta em FTP

O primeiro cenário envolveu o serviço **FTP**, utilizado para transferência de arquivos pela rede e normalmente associado à porta 21.

Com o serviço disponível no Metasploitable 2, foi utilizado o Medusa para realizar tentativas de autenticação com as listas de usuários e senhas preparadas anteriormente.

```bash
medusa -h 192.168.56.102 -U usuarios.txt -P senhas.txt -M ftp
```

Após identificar uma possível combinação válida, a autenticação foi verificada manualmente utilizando o cliente FTP:

```bash
ftp 192.168.56.102
```

Esse teste permitiu observar como senhas simples podem facilitar o acesso indevido quando um serviço não possui mecanismos adequados de proteção.

### 4.2. Teste de autenticação no DVWA (Formulário Web)

O segundo cenário envolveu o **DVWA**, uma aplicação web vulnerável utilizada para estudos de segurança.

A aplicação foi acessada pelo navegador do Kali Linux, utilizando o endereço:

`http://192.168.56.102/dvwa`

Foi analisado o funcionamento do formulário de login, observando o método de envio dos dados e os nomes dos campos utilizados.

O objetivo foi compreender como ferramentas de auditoria podem automatizar tentativas de autenticação em formulários web e como mensagens de erro podem ser utilizadas para identificar tentativas malsucedidas.

O módulo `web-form` do Medusa pode ser utilizado nesse tipo de teste, desde que os parâmetros estejam configurados de acordo com a estrutura do formulário e com a versão da ferramenta instalada.

Para validar o funcionamento, é necessário comparar as respostas do formulário para credenciais válidas e inválidas.

### 4.3. Teste de Password Spraying em SMB

O último cenário envolveu o serviço **SMB**, utilizado principalmente para compartilhamento de arquivos e recursos em redes.

Nesse teste, foi estudada a técnica de **Password Spraying**.

Diferentemente da força bruta tradicional, que testa várias senhas contra um único usuário, o Password Spraying utiliza uma ou poucas senhas comuns contra vários usuários diferentes.

Essa abordagem busca evitar o excesso de tentativas em uma única conta, o que pode reduzir a possibilidade de bloqueios automáticos.

O módulo `smbnt` do Medusa permite realizar testes de autenticação nesse serviço.

Para verificar os compartilhamentos disponíveis no servidor, também foi estudado o uso do cliente SMB:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Esse comando permite listar os compartilhamentos disponibilizados pelo servidor e solicitar autenticação do usuário informado.

---

## 5. Resultados e aprendizados

Durante o estudo dos três cenários, foi possível compreender melhor como ataques de força bruta podem afetar diferentes serviços.

- **FTP:** foi possível entender como credenciais padrão ou senhas fracas podem facilitar tentativas de acesso.
- **DVWA:** o estudo demonstrou como formulários web podem ser alvos de tentativas automatizadas de autenticação e a importância de identificar corretamente as respostas de erro e sucesso.
- **SMB:** foi possível compreender o funcionamento do Password Spraying e como a autenticação em serviços de compartilhamento pode ser explorada quando não existem proteções adequadas.

De maneira geral, os testes e estudos demonstraram que senhas fracas, credenciais padrão e ausência de mecanismos de proteção aumentam os riscos de acesso não autorizado.

---

## 6. Medidas de prevenção

Com base nos conhecimentos adquiridos durante o projeto, algumas medidas podem ajudar a dificultar ataques de força bruta:

- **Utilizar senhas fortes e únicas:** evitar senhas comuns, previsíveis ou utilizadas em vários serviços.
- **Limitar tentativas de autenticação:** implementar mecanismos que controlem tentativas consecutivas de login.
- **Utilizar autenticação em dois fatores (2FA):** adicionar uma camada extra de proteção, dificultando o acesso mesmo quando uma senha é descoberta.
- **Implementar CAPTCHA:** utilizar mecanismos de verificação em formulários web para dificultar tentativas automatizadas.
- **Desativar serviços desnecessários:** manter apenas os serviços realmente utilizados, reduzindo possíveis pontos de entrada.
- **Monitorar registros de acesso:** acompanhar os logs para identificar atividades suspeitas e várias tentativas de autenticação malsucedidas.
- **Utilizar ferramentas de proteção:** soluções como o Fail2ban podem ajudar a identificar e bloquear tentativas repetidas de autenticação.

---

## 7. Conclusão

Este projeto foi uma oportunidade de colocar em prática os conhecimentos que estou adquirindo sobre Segurança da Informação.

Durante o desenvolvimento, pude compreender melhor como funcionam os ataques de força bruta, conhecer a ferramenta Medusa e estudar diferentes serviços que podem ser alvos desse tipo de atividade.

Também foi importante entender a diferença entre as técnicas utilizadas, principalmente entre a força bruta tradicional e o Password Spraying.

Além de aprender sobre ferramentas de segurança, o projeto mostrou como medidas simples, como utilizar senhas fortes, limitar tentativas de login e implementar autenticação em dois fatores, podem fazer diferença na proteção de sistemas.

O principal aprendizado foi perceber que entender como um ataque funciona também ajuda a compreender como prevenir vulnerabilidades e melhorar a segurança de um ambiente.
