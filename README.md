# Projeto Prático — Descoberta de Contas, Compartilhamentos e Testes de Senha (DIO)

**Autor:** Cyber Carlos B  
**Aluno do Curso de Cibersegurança da DIO :** Carlos B

## Sobre o Projeto
Este projeto documenta uma prática de laboratório controlado realizada no âmbito do curso de Cibersegurança da DIO. O objetivo foi observar como um computador na rede vulnerável  pode revelar informações sobre pastas partilhadas e contas de utilizador, e demonstrar como senhas fracas ou repetidas facilitam o acesso indevido a sistemas e páginas de entrada quando não existem proteções adequadas. Foi realizada utilizando a maquina vulnerável Metasploitable 2 direcionada pela aula.

Todo o trabalho foi executado num ambiente de teste isolado (`192.168.56.101`), com finalidade estritamente educativa e defensiva.

---

## Passo a Passo e Explicação das Capturas de Ecrã

### 1. Levantamento inicial do computador na rede (SMB)
![Enumeração SMB](imagem/enunsmb.png)

**O que foi feito:** Foi pedido ao sistema que fizesse um levantamento geral sobre o computador de teste na rede e guardasse esse relatório num ficheiro de texto para consulta posterior.

**O que significa na prática:** Antes de avaliar falhas, é preciso saber com quem estamos a falar. Nesta etapa, o computador de teste revelou a que grupo de trabalho pertence (`WORKGROUP`), o seu nome na rede (`METASPLOITABLE`) e quais serviços de comunicação e partilha estavam ativos. Quando um equipamento responde com tantos detalhes sem exigir credenciais, facilita o mapeamento da rede.

---

### 2. Identificação de contas de utilizador e criação da lista de nomes
![Utilizadores encontrados para wordlist](imagem/userssmb.png)

**O que foi feito:** A partir das informações recolhidas no passo anterior, foram listadas várias contas de utilizador existentes no sistema alvo (como `games`, `nobody`, `www-data`, `root`, `backup`, `msfadmin`, `ftp`, entre outras) para montar uma lista de nomes (`smb_users.txt`).

**O que significa na prática:** Tentar adivinhar um nome de utilizador e uma senha ao mesmo tempo é muito mais difícil do que já conhecer os nomes das contas existentes. Descobrir quais utilizadores existem reduz bastante o trabalho de quem testa a segurança do ambiente e mostra a importância de não expor listas de contas internas.

---

### 3. Validação de acesso e verificação de pastas partilhadas
![Utilizador validado com permissão de Admin](imagem/uservalidadosmb.png)

**O que foi feito:** Foi testada a ligação às pastas partilhadas do computador de teste usando a conta `msfadmin` e a respetiva senha (`msfadmin`), listando os recursos disponíveis (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e a pasta pessoal `msfadmin`).

**O que significa na prática:** A ligação foi aceite e confirmou que a conta tinha permissões administrativas no contexto testado. Na prática, isso mostra o risco de utilizar senhas óbvias ou iguais ao nome do utilizador, bem como de deixar áreas sensíveis acessíveis sem controlo rigoroso.

---

### 4. Teste automatizado de senhas numa página de entrada na web
![Brute force web com sucesso no DVWA](imagem/bruteweb.png)

**O que foi feito:** Foi executada uma verificação automatizada na página de entrada da aplicação web (`DVWA`), testando combinações de utilizadores (`user1.txt`) e senhas comuns (`pass.txt`, como `password`, `msfadmin`, `123456` e `qwerty`) para observar quais combinações eram aceites.

**O que significa na prática:** Em vez de digitar senha por senha manualmente, uma ferramenta automática testa várias combinações em sequência. O registo mostra que várias combinações simples funcionaram, evidenciando o perigo de senhas curtas ou previsíveis e da falta de bloqueio após várias tentativas falhadas seguidas.

---

### 5. Confirmação de entrada na aplicação web
![Acesso à aplicação web](imagem/acess_web.png)

**O que foi feito:** Após identificar combinações válidas no teste anterior, foi confirmado o acesso efetivo à página da aplicação web.

**O que significa na prática:** Quando uma combinação simples é aceite sem barreiras adicionais, qualquer pessoa que a descubra consegue entrar na aplicação como se fosse um utilizador legítimo.

---

### 6. Teste automatizado de senhas no serviço de ficheiros (FTP) e acesso concluído
![Brute force FTP realizado com sucesso](imagem/vuln_ftp.png)

**O que foi feito:** O mesmo tipo de teste automático de combinações de utilizador e senha foi aplicado ao serviço de transferência de ficheiros (`FTP`), identificando a combinação válida `msfadmin` / `msfadmin`, e em seguida foi aberta uma sessão direta nesse serviço com as credenciais encontradas.

**O que significa na prática:** Assim que o par utilizador e senha correto foi confirmado, a ligação ao serviço de ficheiros foi concluída com sucesso. Em ambientes reais, uma falha como esta pode permitir ler, enviar ou alterar ficheiros importantes se a conta tiver permissão sobre eles.

---

## Medidas de Prevenção e Boas Práticas
- **Criar senhas fortes e únicas:** Evitar senhas óbvias como `123456`, `password`, `qwerty` ou iguais ao nome do utilizador, e não reutilizar a mesma senha em vários serviços.
- **Limitar tentativas de acesso:** Configurar bloqueio temporário ou atraso após várias tentativas incorretas de entrada.
- **Aplicar o princípio do menor privilégio:** Dar a cada conta apenas as permissões estritamente necessárias para o trabalho que ela realiza.
- **Restringir e atualizar serviços:** Desativar serviços e partilhas que não são necessários, isolar a rede e manter os sistemas atualizados.
