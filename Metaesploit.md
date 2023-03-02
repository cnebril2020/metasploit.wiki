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







