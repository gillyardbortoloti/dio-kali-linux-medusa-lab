# dio-kali-linux-medusa-lab
Desafio pratico sobre o curso:  Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

# 🔐 Desafio DIO - Kali Linux e Medusa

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

*Figura 10 - Após a identificação do serviço FTP ativo, foi criada uma wordlist contendo nomes de usuários comuns para os testes de autenticação.*

---

![Criar WordListSenhasFTP](images/CriarWordListSenhasFTP.png)

*Figura 11 - Criação da wordlist contendo senhas comuns para utilização nos testes de autenticação..*


---

![BruteForceFTP](images/BruteForceFTP.png)

*Figura 12 - Execução do teste de autenticação automatizada contra o serviço FTP utilizando a ferramenta Medusa.*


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

*Figura 17 - Realização dos testes automatizados de autenticação utilizando a ferramenta Medusa..*


---

---
![AcessoDVWASucesso](images/AcessoDVWASucesso.png)

*Figura 18 - Usando as credenciais encontradas, acessamos com sucesso o serviço WEB do DVWA.*


---

## Cenário 3 - SMB

### Objetivo

Avaliar os riscos associados à utilização de credenciais fracas em serviços de compartilhamento de arquivos SMB e compreender como falhas na autenticação podem comprometer recursos de rede.

### Procedimento

Inicialmente foi realizada a enumeração do serviço SMB presente na máquina Metasploitable 2 com o objetivo de identificar usuários e recursos compartilhados disponíveis no ambiente de laboratório.

Após a fase de reconhecimento, foram elaboradas listas simples contendo nomes de usuários identificados e senhas comumente utilizadas em ambientes vulneráveis. Em seguida, foi utilizada a ferramenta Medusa, executada a partir do Kali Linux, para automatizar testes de autenticação contra o serviço SMB.

Os testes foram realizados exclusivamente em ambiente controlado e com finalidade educacional. Durante a execução, foi possível validar credenciais ativas e confirmar o acesso autorizado ao serviço SMB, demonstrando o impacto que senhas fracas ou previsíveis podem causar na segurança de sistemas e compartilhamentos de rede.

### Resultados

- Identificação de usuários disponíveis no serviço SMB.
- Validação de credenciais existentes no ambiente de laboratório.
- Confirmação de acesso autorizado ao compartilhamento de rede.
- Compreensão dos riscos associados ao uso de senhas fracas.
- Demonstração da importância de controles de autenticação mais robustos.
- Análise do impacto potencial de acessos não autorizados em ambientes corporativos.

### Evidências

![EnumerandoSMBMeta](images/EnumerandoSMBMeta.png)

*Figura 19 - Enumerando o serviço SMB do alvo.*


---

![SMBUsersDetectados](images/SMBUsersDetectados.png)

*Figura 20 - Encontrado varios Usuarios deste serviço.*


---

![CriarWordListUsersSMB](images/CriarWordListUsersSMB.png)

*Figura 21 - Criando WorldList de usuarios mais comuns para o ataque ao SMB.*


---

![CriarWordListSenhasSMB](images/CriarWordListSenhasSMB.png)

*Figura 22 - Criando WorldList de senhas mais comuns para o ataque ao SMB.*


---

![CredencialSMBSucess](images/CredencialSMBSucess.png)

*Figura 23 - Realizado o ataque de força bruta ao SMB do alvo e encontrado credencial com sucesso.*


---

![AcessoSMBCompletado](images/AcessoSMBCompletado.png)

*Figura 24 - Realizado a tentativa de acesso ao serviço com a credencial encontrada, obtendo sucesso.*


---
## Recomendações de Mitigação

Com base nos resultados observados durante os laboratórios, as seguintes medidas são recomendadas:

- Utilização de senhas fortes e complexas.
- Implementação de autenticação multifator (MFA).
- Bloqueio temporário após múltiplas tentativas de autenticação.
- Monitoramento contínuo dos logs de acesso.
- Princípio do menor privilégio para contas de usuários.
- Alteração de credenciais padrão em sistemas e aplicações.
- Atualização periódica dos sistemas e serviços.

---
## Considerações Finais

A realização deste laboratório proporcionou uma visão prática sobre os riscos associados a credenciais fracas em diferentes serviços, como FTP, aplicações web e SMB. A utilização do Kali Linux e da ferramenta Medusa em ambiente controlado permitiu compreender como ataques de autenticação automatizados podem explorar vulnerabilidades comuns.

Além do aspecto técnico, o projeto reforçou a importância da adoção de boas práticas de segurança, incluindo políticas robustas de senhas, monitoramento de acessos, bloqueio de tentativas excessivas de autenticação e utilização de mecanismos adicionais de proteção, como autenticação multifator.

A experiência contribuiu significativamente para o entendimento dos conceitos apresentados no curso e para o desenvolvimento das habilidades práticas em auditoria e análise de segurança da informação.

