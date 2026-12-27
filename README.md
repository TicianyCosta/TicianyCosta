```console
ticiany@homelab:~$ cat incidente-ssh.txt

04/12/2026
17:56:49  login aceito     kali
17:58:02  senha incorreta  vboxuser
17:58:07  senha incorreta  vboxuser
17:58:11  senha incorreta  vboxuser
17:58:13  conexão encerrada

origem    mesmo IP interno nas 3 falhas
padrão    T1110, força bruta
veredito  era eu, testando meu lab
```

**Ticiany Costa**, Pará. Engenharia de Software, indo para SOC.<br>
Ataco minhas próprias máquinas virtuais e depois leio os logs para ver o que ficou registrado.

### `~/labs`

| repo | o que aconteceu |
|:--|:--|
| [`analise-logs-ssh`](https://github.com/TicianyCosta/home-lab-ciberseguranca) | O incidente aí de cima, investigado com `journalctl` e `grep`. |
| [`nmap`](https://github.com/TicianyCosta/lab-nmap-metasploitable) | 23 portas TCP abertas em um host só. Telnet incluso. |
| [`brute-force`](https://github.com/TicianyCosta/desafio-dio-medusa-bruteforce) | `msfadmin:msfadmin` abriu o FTP e o `ADMIN$` do SMB. |
| [`dos-rdp`](https://github.com/TicianyCosta/lab_ataque_dos_rdp_windows_xp) | 210 bytes na porta 3389 e o Windows XP reiniciou. MS12-020. |
| [`backdoor`](https://github.com/TicianyCosta/estudo-dio-backdoor-em-windows-7) | Conexão reversa no Windows 7: como funciona e como se defender. |

<sub>Tudo em VM minha, em rede isolada.</sub>

### `~/ferramentas`

```
logs       journalctl  grep
rede       nmap  enum4linux  smbclient
ataque     metasploit  medusa
base       linux  openssh  virtualbox  aws iam
código     python  sql  git
```

### `~/certificados`

[AWS Certified Cloud Practitioner](https://www.credly.com/badges/b38a5f01-4bd8-4ca2-be8c-8d419bebaaf7/public_url)<br>
[AWS re/Start Graduate](https://www.credly.com/badges/7dcd25f0-3e99-4f42-aebd-a9465396ae6f/public_url)<br>
[Introduction to Cybersecurity, Cisco](https://www.credly.com/badges/ae0ca611-b91b-42e3-bc07-1be2645ba8c5/public_url)<br>
HackTheBox Academy: [Linux Fundamentals](https://academy.hackthebox.com/achievement/badge/fb53eb0f-b15f-11f1-82d1-bea50ffe6cb4), [Cyber Starter](https://academy.hackthebox.com/achievement/badge/063b46c8-b622-11f1-82d1-bea50ffe6cb4), [Academician](https://academy.hackthebox.com/achievement/badge/07e6476d-b162-11f1-82d1-bea50ffe6cb4), [Philomath](https://academy.hackthebox.com/achievement/badge/da8c5e20-a8b5-11f1-82d1-bea50ffe6cb4)

<details>
<summary><code>ls -a</code> (cursos)</summary>

```
segurança/
  Cyber Academy 2025, 40h (FEBRABAN)
  Resposta a Incidentes, simulação (Datacom / Forage)
  Cybersecurity, simulação (NY Jobs CEO Council / Forage)
  Cybersecurity, simulação (Mastercard / Forage)
  Introdução à Coleta e Análise de Segurança Cibernética
  Princípios da Cibersegurança
  Introdução à Cibersegurança com o Santander

linux-e-redes/
  Fundamentos do Linux (HackTheBox)
  Acesso Remoto a Máquinas Linux
  Gerenciando Usuários no Linux
  Manipulando Arquivos no Linux
  Fundamentos de Redes de Computadores
  Sistemas Operacionais e Máquinas Virtuais

ataque/
  Fundamentos de Testes de Invasão
  Técnicas de Varredura de Rede
  Enumeração e Exploração de Vulnerabilidades
  Tópicos em Engenharia Social
```

</details>

### `~/contato`

[linkedin.com/in/ticiany-costa](https://linkedin.com/in/ticiany-costa)<br>
[ticiany.engineer@gmail.com](mailto:ticiany.engineer@gmail.com)
