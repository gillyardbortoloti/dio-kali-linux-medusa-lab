# dio-kali-linux-medusa-lab
Desafio pratico sobre o curso:  Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

# Desafio DIO - Kali Linux e Medusa

## Sobre o Projeto

Este repositório documenta a realização do desafio prático da DIO envolvendo o uso do Kali Linux e da ferramenta Medusa em ambientes controlados para fins educacionais e de auditoria de segurança.

O objetivo foi compreender o funcionamento de ataques de força bruta, validar vulnerabilidades em laboratórios controlados e estudar técnicas de mitigação.

---

## Objetivos

- Configurar ambiente de laboratório com máquinas virtuais.
- Utilizar Kali Linux para auditoria de segurança.
- Realizar testes de autenticação em serviços vulneráveis.
- Entender riscos associados a senhas fracas.
- Aplicar recomendações de hardening e mitigação.
- Documentar todo o processo utilizando GitHub.

---

## Ambiente Utilizado

| Máquina | Função |
|----------|----------|
| Kali Linux | Máquina atacante |
| Metasploitable 2 | Máquina vulnerável |
| DVWA | Aplicação web vulnerável |
| VirtualBox | Virtualização |
| Medusa | Ferramenta de auditoria de autenticação |

---

## Configuração do Ambiente

### Kali Linux

- Atualização do sistema
- Instalação das ferramentas necessárias
- Configuração da interface de rede

### Criação da Máquina Virtual

![Figura 1 - Criação da máquina virtual](images/Virtualbox.png)

---


*Figura 1 - Criação da máquina virtual Kali Linux.*

---

### Configuração da VM

![Configuração da VM](images/ConfigRedeVM.png)

*Figura 2 - Configuração de rede da máquina virtual.*

---

### Criação do Usuário

![Usuário criado](images/UserCriado.png)

*Figura 3 - Usuário criado durante a instalação.*

---

### Configuração da Rede

![Configuração da Rede](images/IP_VM_Kali.png)

*Figura 4 - Configuração IP da máquina Kali Linux.*

---



### Metasploitable 2

- Configuração Host-Only
- Validação da conectividade


![Criado a VM](images/VM_Metas.png)

*Figura 5 - Criação da VM do MetaSploitable.*

---
![Configuração Host_only](images/Host-only_Metas.png)

*Figura 6 - Configuração do Host Only da VM.*

---

![Validado o IP](images/Metas_IP_Config.png)

*Figura 7 - Validado o IP.*

---
---

![Validado o IP](images/Ping_IP_Meta-kali.png)

*Figura 8 - Validado o IP na VM do Kali Linux.*


![Validando portas aberta com nmap](images/Ping_IP_Meta-kali.png)

*Figura 9 - Validando portas abertas no alvo de Ataque com o Nmap.*


---

## Cenário 1 - Auditoria de FTP

### Objetivo

Avaliar a robustez das credenciais em um serviço FTP vulnerável.

### Procedimento

Inicialmente foi realizada a identificação dos serviços disponíveis na máquina vulnerável Metasploitable 2, permitindo verificar a exposição do serviço FTP para utilização no laboratório.

Após a identificação do serviço, foi criada uma wordlist simples contendo combinações de usuários e senhas comumente utilizadas em ambientes vulneráveis e cenários de treinamento. O objetivo desta etapa foi demonstrar como credenciais fracas ou previsíveis podem representar um risco para a segurança dos sistemas.

Em seguida, foi utilizada a ferramenta Medusa, presente no Kali Linux, para automatizar tentativas de autenticação contra o serviço FTP disponibilizado pela máquina alvo. O teste foi realizado exclusivamente em ambiente controlado de laboratório, com autorização para fins educacionais.

Ao final da execução, foi possível validar credenciais ativas no serviço FTP e confirmar o acesso ao sistema de forma autorizada, demonstrando a importância da adoção de políticas robustas de senhas e mecanismos de proteção contra tentativas de autenticação automatizadas.


### Resultados

 Identificação do serviço FTP ativo na máquina Metasploitable 2.
- Criação de uma wordlist personalizada para os testes de autenticação.
- Validação de credenciais existentes no ambiente de laboratório.
- Confirmação do acesso ao serviço FTP utilizando credenciais válidas.
- Compreensão dos riscos associados ao uso de senhas fracas ou previsíveis.
- Análise da importância de controles de segurança para mitigação de ataques de força bruta.

### Evidências


![CriarArquivoUsersFTP](images/CriarArquivoUsersFTP.png)

*Figura 10 - Apos a verificação da porta 21(FTP) estar aberta, crio a World List de Usuarios mais comuns.*

---

![Criar WordListSenhasFTP](images/CriarWordListSenhasFTP.png)

*Figura 11 - Apos a verificação da porta 21(FTP) estar aberta, crio a World List de Senhas mais comuns.*


---

![BruteForceFTP](images/BruteForceFTP.png)

*Figura 12 - Realizando o comando de ataque de força bruta na serviço de FTB usando a Medusa e encontrando Login com sucesso.*


---

![AcessoFTPSucess](images/AcessoFTPSucess.png)

*Figura 13 - Evidencia do acesso ao FTP concluido com as credencias encontradas.*


---

## Cenário 2 - Aplicação Web DVWA

### Objetivo

Compreender os riscos relacionados à utilização de credenciais fracas e mecanismos de autenticação inadequados em aplicações web.

### Procedimento

Inicialmente foi realizado o acesso à página de autenticação da aplicação DVWA (Damn Vulnerable Web Application) hospedada no ambiente de laboratório. Como etapa de validação, foi efetuada uma tentativa de login utilizando credenciais aleatórias, observando-se que a aplicação retornava uma mensagem de falha na autenticação.

Posteriormente, foram criadas listas simples contendo nomes de usuários e senhas comumente utilizadas em ambientes vulneráveis. Utilizando a ferramenta Medusa no Kali Linux, foi realizado um teste automatizado de autenticação contra a aplicação web em ambiente controlado.

Durante a execução dos testes, foram identificadas credenciais válidas presentes na aplicação, permitindo o acesso à interface administrativa do sistema. Essa atividade demonstrou como o uso de senhas fracas ou previsíveis pode comprometer a segurança de aplicações web.

### Resultados

- Identificação do comportamento da página de autenticação diante de tentativas válidas e inválidas.
- Validação de credenciais existentes no ambiente de laboratório.
- Compreensão do funcionamento de testes automatizados de autenticação em aplicações web.
- Demonstração dos riscos associados ao uso de senhas fracas.
- Observação da necessidade de mecanismos de proteção contra tentativas repetidas de autenticação.

### Lições Aprendidas

Este cenário permitiu compreender a importância da implementação de políticas de senhas fortes, limitação de tentativas de login, autenticação multifator (MFA) e monitoramento de acessos suspeitos. Também foi possível observar como aplicações vulneráveis podem ser comprometidas quando não possuem controles adequados de segurança.

### Evidências

![DVWA_Falha](images/DVWA_Falha.png)

*Figura 14 - Acesso ao serviço Web DVWA e evidencia da mensagem de falha na autenticação e visualizando o mesmo.*


---

![CriarWordListUsersDVWA](images/CriarWordListUsersDVWA.png)

*Figura 15 - Criando a WorldList de usuarios mais comuns para o ataque.*


---
![CriarWordListSenhasDVWA](images/CriarWordListSenhasDVWA.png)

*Figura 16 - Criando a WorldList de senhas mais comuns para o ataque.*


---

---
![BruteForceDVWA](images/BruteForceDVWA.png)

*Figura 17 - Realizando o atque de força bruta com a Meduza, e encontrado diversas credencias compativeis.*


---

---
![AcessoDVWASucesso](images/AcessoDVWASucesso.png)

*Figura 18 - Usando as credenciais encontradas, acessamos com sucesso o serviço WEB do DVWA.*


---
