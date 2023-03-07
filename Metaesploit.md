herramienta orientada al exploit de vulnerabilidades en maquinas pero viene todo hecho, esta bien para empezar con el google summer of code pero intentar explorar más por mi cuenta.

--> usuario root : ```sudo su``` (evitar que te pida contraseñas)

ANTES DE INICIAR LA CONSOLA DE METASPLOIT:

1. ```service postgresql start``` --> iniciar base de datos de SQL, nos permite almacenar datos concurrentes de todo el proceso de pentesting. Interesante para que vaya mas rápido todo.
2. ```msfdb``` <> --> base de datos de metasploit para tener diferentes herramientas 
3. ```msfconsole <-q>``` --> te abre la consola de metasploit, "-q" es para ir directamente a la consola.

USANDO WORKSPACES:

1. ```workspaces```

MODULES:

1. Exploit --> take advantage of a system vulnerability and install a payload that gives you the power to control the system through the exploit. 
2. To load a module you use ```use```, if a module is loaded correctly it will appear in red.
3. Inside a module you can use: <show> for more info, <show options> for the options you can customize for the module, <show payloads> for showing the payloads for different ways to approach an attack, <show targets> to display the targets, <show info> to display some info for the exploit
4. Learn how to search for an exploit it will be important so we can use the search command: <type:> ... <platform:> ... ; for example --> ```search type:exploit platform:windows flash```. It will display a list of modules that is a ranked list.
5. To set an specific option in <show options> you use <set> Retries, for example.
6. When you set the options you go for it tipping <exploit> 

Metasploit MODULES (well-explained):

En la dirección /usr/share/metasploit-framework/modules --> se encuentran los diferentes módulos que usa metasploit para el hacking.
1. Exploit: for you tu take advantage of a system vulnerability (sorted by operating system)
2. Payloads: access or control of the system, makes you own the system. Singles --> small pieces of code design to take 1 single actions. Stages --> they are used to create a communication between the attacker and the target. Stages --> very very large payload to give you full access to the system.
3. Auxiliary: unique type of attacks. They allow you to scan the target system.
4. Encoders: reencode pyaloads or exploits. Evasion techniques 
5. Nops: no operation, causes the cpu to do nothing for an entire clock cicle. Allow a system to perform a specific code after you had exploited the buffer overflow.
6. Post: after the system is been exploit. Extra pieces of functionality --> they allow you to do some things when you own the system.

AUXILIARY ESCANNERS:
1. nmap --> to perform scann. ```nmap -sT <IP>```: detects the open ports of the target machine
2. Manera mas discreta de hacer nmap para que el taget no lo detecte como un scan --> ```nmap -sS```
3. to detect the ssh session that your target is running ("secure shell" --> connect between 2 comp): "search ssh_version" ; "use auxiliary/scanner/ssh/ssh_version", "options" and "set <...>"

(Podemos explotar fácilmente máquinas vulnerables si están conectadas a la misma red wifi, por eso mismo es peligroso conectarse a wifis publicas que no sabes quien está mirando. )

BASIC EXPLOITATION:
1. 





