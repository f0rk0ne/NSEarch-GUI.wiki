<h1>Motor de búsqueda de scripts Nmap</h1>
<p align="justify">Es un fork de la aplicación NSEarch de <a href="https://github.com/jtibaquira/nsearch">Jacobo Tibaquirá</a> de la comunidad <a href="https://www.dragonjar.org">DragonJAR</a>, el cual integra una interfaz gráfica y agrega nuevos comandos.</o>
<br>
<p aling="justify">A continuación encuentra una descripción de las funcionalidades de la aplicación.</p>

- <a href="#console">NSEarch Consola</a>
- <a href="#gui">NSEarch GUI</a>

<h2 id="console">Consola</h2>
<br>
<h3>Ejecución</h3>

Iniciar NSEarch en modo consola.

```
./nsearch
o
source NSEarchEnv/bin/activate
python3.x nsearch.py
deactivate
```

Cuando se ejecuta el comando update scripts o en algunos escaneos de Nmap es necesario iniciar la aplicación con privilegios de administrador.

```
./nsearch_root
o
sudo -E env PATH=$PATH ./nsearch
```

<br>
La versión de consola de la aplicación tiene los siguientes comandos:
<br>

- <a href="#search">search</a>
- <a href="#addfav">addfav</a>
- <a href="#modfav">modfav</a>
- <a href="#delfav">delfav</a>
- <a href="#showfav">showfav</a>
- <a href="#showcat">showcat</a>
- <a href="#doc">doc</a>
- <a href="#update">update</a>
- <a href="#run">run</a>
- <a href="#history">history</a>
- <a href="#last">last</a>
- <a href="#clear">clear</a>

<h3 id="search">Buscar</h3>
<p align="justify">Permite buscar scripts NSE por nombre, autor y categoría.</p>
<br>

```
nsearch🐉️> help search
Plugins de Nsearch                                           
                                                               
  Busca scripts                                                
                                                               
  name      Buscar por el Nombre del Script                    
                                                               
  category  Buscar por Categoria                               
                                                               
  author    Buscar por Autor                                   
                                                               
  Uso       search name:http o search http                     
            search category:exploit                            
            search author:fyodor                               
            search name:http category:exploit author:fyodor

nsearch🐉️> search name:https
                                                   
                          Resultados para name:https                           
                                                                               
                                                                               
   289. https-redirect                 309. ip-https-discover                  
                                                                               
                                                                               
Desea ver la ayuda de algún script (0 salir/scriptid ):
```

<br>
<h3 id="addfav">Agregar Favoritos</h3>
<p align="justify">Permite agregar un script NSE a favoritos y asignarle una puntuación.</p>
<br>

```
nsearch🐉️> help addfav
  Plugins de Nsearch                                            
                                                                
  Establece un script como Favorito                             
                                                                
  name     Nombre del Script                                    
                                                                
  ranking  Ranking del Script (normal, genial, super-genial)    
                                                                
  Uso      addfav name:http-ls ranking:genial                   
           o addfav name:http-ls

nsearch🐉️> addfav name:https-redirect ranking:genial

[+] El Script https-redirect se adiciono en la tabla de favoritos
```

<br>
<h3 id="modfav">Actualizar Favoritos</h3>
<p align="justify">Permite actualizar el ranking de los scripts favoritos.</p>
<br>

```
nsearch🐉️> help modfav
  Plugins de Nsearch                                               
                                                                   
  Actualiza un script Favorito                                     
                                                                   
  name        Nombre del Script                                    
                                                                   
  newranking  Ranking del Script (normal, genial, super-genial)    
                                                                   
  Uso         modfav name:http newranking:genial 

nsearch🐉️> modfav name:https-redirect newranking:super-genial

[+] El Script https-redirect fue Actualizado
```

<br>
<h3 id="delfav">Eliminar Favoritos</h3>
<p align="justify">Permite eliminar un script NSE de favoritos.</p>
<br>

```
nsearch🐉️> help delfav
  Plugins de Nsearch                            
                                                
  Elimina un script como Favorito               
                                                
  name  Nombre del Script                       
                                                
  Uso   delfav name:http-ls o delfav http-ls  

nsearch🐉️> delfav name:https-redirect

  [+] El script https-redirect se elimino de los Favoritos
```

<br>
<h3 id="showfav">Mostrar Favoritos</h3>
<p align="justify">Lista todos los favoritos.</p>
<br>

```
nsearch🐉️> help showfav
  Plugins de Nsearch                                            
                                                                
  Muestra los Scripts Favoritos                                 
                                                                
  name     Nombre del Script                                    
                                                                
  ranking  Ranking del Script (normal, genial, super-genial)    
                                                                
  Uso      showfav name:http-ls o showfav http-ls               
           showfav ranking:genial                               
           showfav name:http ranking:genial

nsearch🐉️> showfav
  Nombre            Valoración            
                                          
  acarsd-info       normal        ⭐️      
                                          
  afp-serverinfo    normal        ⭐️      
                                          
  https-redirect    normal        ⭐️      
                                          
  smb-system-info   genial        ⭐️⭐️    
                                          
  weblogic-t3-info  super-genial  ⭐️⭐️⭐️  
```

<br>
<h3 id="showcat">Mostrar Categorías</h3>
<p align="justify">Lista las categorías y muestra los scripts pertenecientes a estas.</p>
<br>

```
nsearch🐉️> help showcat
  Plugins de Nsearch                                            
                                                                
  Muestra las categorías y permite ver la ayuda de los scripts  
                                                                
  id       Id del script                                        
                                                                
  name     Nombre del Script                                    
                                                                
  Uso      showcat                                              
           showcat id:1 o showcat 1                             
           showcat name:auth o showcat auth 

nsearch🐉️> showcat
   🐉️ Categorias                                                               
   ├── 1. 🐲️ auth                                                              
   ├── 2. 🐲️ broadcast                                                         
   ├── 3. 🐲️ brute                                                             
   ├── 4. 🐲️ default                                                           
   ├── 5. 🐲️ discovery                                                         
   ├── 6. 🐲️ dos                                                               
   ├── 7. 🐲️ exploit                                                           
   ├── 8. 🐲️ external                                                          
   ├── 9. 🐲️ fuzzer                                                            
   ├── 10. 🐲️ intrusive                                                        
   ├── 11. 🐲️ malware                                                          
   ├── 12. 🐲️ safe                                                             
   ├── 13. 🐲️ version                                                          
   └── 14. 🐲️ vuln                                                             
                                                                               
                                                                               
Desea ver alguna categoría (0 salir/catid): 6

                                          🐉️ dos 🐉️                                                    
                                                                                                                
                                                                                                                
   28. broadcast-avahi-dos            240. http-slowloris                 316. ipv6-ra-flood                    
                                                                                                                
   480. smb-flood                     490. smb-vuln-conficker             492. smb-vuln-cve2009-3103            
                                                                                                                
   493. smb-vuln-ms06-025             494. smb-vuln-ms07-029              495. smb-vuln-ms08-067                
                                                                                                                
   496. smb-vuln-ms10-054             499. smb-vuln-regsvc-dos                                                  
                                                                                                                
                                                                                                                
Desea ver la ayuda de algún script (0 salir/scriptid ): 
```

<br>

<h3 id="doc">Doc</h3>
<p align="justify">Muestra la ayuda del script NSE.</p>
<br>

```
nsearch🐉️> help doc
  Plugins de Nsearch                                  
                                                      
  Muestra la documentación de un script seleccionado  
                                                      
  Uso    doc <nombre del script incluido>  

nsearch🐉️> doc https-redirect

                             💻️ https-redirect 💻️                                              
                                                                                                                
                                                                                                                
  Categories : version                                                                                          
                                                                                                                
  Author : Daniel Miller                                                                                        
                                                                                                                
  License : https://nmap.org/book/man-legal.html                                                                
                                                                                                                
  Script Web : https://nmap.org/nsedoc/scripts/https-redirect.html                                              
                                                                                                                
  Script Download : https://svn.nmap.org/nmap/scripts/https-redirect.nse                                        
                                                                                                                
                                                                                                                
  Description :                                                                                                 
                                                                                                                
  Check for HTTP services that redirect to the HTTPS on the same port.                                          
                                                                                                                
                                                                                                                
  Usage :                                                                                                       
                                                                                                                
  nmap -sV <target>                                                                                             
                                                                                                                
                                                                                                                
  Requires :                                                                                                    
                                                                                                                
  https://nmap.org/nsedoc/lib/comm.html                                                                         
  https://nmap.org/nsedoc/lib/string.html                                                                       
  https://nmap.org/nsedoc/lib/shortport.html                                                                    
  https://nmap.org/nsedoc/lib/nmap.html                                                                         
  https://nmap.org/nsedoc/lib/url.html
```

<br>
<h3 id="update">Actualizar</h3>
<p align="justify">Permite Actualizar la Base datos o descargar los scripts NSE faltantes de la web <a href="https://www.nmap.org" target="_blank">Nmap</a>.</p>
<br>

```
nsearch🐉️> help update
 Plugins de Nsearch                                                
                                                                    
  Actualiza la base de datos o descarga nuevos scripts NSE          
                                                                    
  db       Busca actualizaciones de la Base de datos                
                                                                    
  scripts  Descarga los scripts NSE faltantes de la web nmap.org    
                                                                    
  Uso      update db o update scripts 

nsearch🐉️> update db
                                                                                                                
  La Base de Datos esta Actualizada !     

nsearch🐉️> update scripts

  No existen nuevos scripts!     
```

<br>
<h3 id="run">Run</h3>
<p align="justify">Ejecuta un escaneo de Nmap basado en las plantillas yaml.</p>

<h4>Plantilla</h4>
<br>
<p align="justify">Para crear una plantilla Nmap, es necesario crear un archivo yaml y asignar el mismo nombre del archivo al ítem principal, en el ítem arguments se asignan los parámetros para el escaneo Nmap.</p>

default.yaml
```
default:
  arguments: '-sV -p1-5000'
```

```
nsearch🐉️> help run
  Plugins de Nsearch                                               
                                                                   
  Ejecuta nmap usando las plantillas                               
                                                                   
  net        Red o Host Objetivo                                   
                                                                   
  template   Nombre de la plantilla                                
                                                                   
  templates  Verifica y muestra los archivos de plantillas         
                                                                   
  Uso        run net:127.0.0.1 template:default o run templates  

nsearch🐉️> run templates

  Archivo                 Plantilla  Estado  Argumentos                                                         
                                                                                                                
  templates/default.yaml  default    👍      -sV -p1-5000                                                       
                                                                                                                
  templates/http.yaml     http       👍      -sV -p http --script "(http-*) and not (http-slowloris or          
                                             http-brute)"                                                       
                                                                                                                
  templates/ping.yaml     ping       👍      -sn -v                                                             
                                                                                                                
  templates/ssh.yaml      ssh        👍      -sV -p ssh --script ssh2-enum-algos                                
                                                                                                                
  Total Archivo(s) 4 

nsearch🐉️> run net:localhost template:default

 ▰▰▰▰▰▰▰ Ejecutando Escaneo localhost

                           Scan results for localhost                                           
                                                                                                                
  Nmap Version 7.70                                                                                             
  /usr/bin/nmap -v -oX - -sV -p1-5000 localhost                                                                 
                                                                                                                
                                                                                                                
  Host:  127.0.0.1                                                                                              
  Name:localhost Type:user                                                                                      
  State:up Reason:syn-ack ttl:0                                                                                 
                                                                                                                
  protocol  Port  State  Reason   ttl  Service  Service Product  cpe                                            
  tcp       80    open   syn-ack  0    http                                                                     
                                                                                                                
  Nmap done at Wed Jan  4 18:53:03 2023; 1 IP address (1 host up) scanned in 7.16 seconds                       
  Start time: Wed Jan  4 18:52:56 2023                                                                          
  End time: Wed Jan  4 18:53:03 2023                                                                            
  Elapsed: 7.16         
```

<br>
<h3 id="history">Historial</h3>
<p align="justify">Muestra el histórico de comandos ejecutados.</p>
<br>

```
nsearch🐉️> history

   1. search name:https                                                         
                                                                                
   2. addfav name:https-redirect ranking:genial                                 
                                                                                
   3. modfav name:https-redirect newranking:super-genial                        
                                                                                
   4. delfav name:https-redirect                                                
                                                                                
   5. showfav                                                                   
                                                                                
   6. showcat                                                                   
                                                                                
   7. doc https-redirect                                                        
                                                                                
   8. update db                                                                 
                                                                                
   9. update scripts                                                            
                                                                                
   10. doc https-redirect                                                       
                                                                                
   11. run templates                                                            
                                                                                
   12. run net:localhost template:http                                          
                                                                                
   13. run net:localhost template:default
                                                                                                                                    
Desea ejecutar algún comando ?(0 salir/histid): 
```

<br>
<h3 id="last">last</h3>
<p align="justify">Ejecuta el último comando.</p>
<br>
<h3 id="clear">Clear</h3>
<p align="justify">Limpia la salida de la consola.</p>
<br>

<h2 id="gui">GUI</h2>
<br>
<p align="justify">La interfaz gráfica brinda al usuario la posibilidad de visualizar la ayuda de los scripts y administrar los favoritos desde una ventana.</p>
<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/77067446/211212418-1f6ea34e-1433-4f9d-b0f3-d7cb3d320934.png" title="NSEarch GUI"/>
</p>
<br>
<h3 id="Configuracion">Configuración</h3>
<br>
<p align="justify">La GUI fue escrita en PySide6, por lo cual se pueden configurar varias opciones para obtener mayor nivel de personalización de la interfaz.</p>
<br>
<p align="center">
    <img title="NSEarch GUI - Configuración" src="https://user-images.githubusercontent.com/77067446/211041327-8ff0605a-75e7-4cff-a462-731d1130443c.png"/>
</p>
<br>
<p align="justify">Opciones de configuración de la interfaz.</p>
<br>

1. Configurar el idioma
2. Configurar el tema
3. Activar buscar al teclear
4. Seleccionar la opción de búsqueda
5. Activar la animación de la pantalla inicial
6. Configurar la posición del titulo de los paneles
7. Visualizar la ayuda de los scripts NSE en una sola pestaña
8. Seleccionar la cantidad de pestañas para visualizar la ayuda de los scripts NSE

<br>
<h3>Menus</h4>
<p align="justify">Las configuraciones pueden ser modificadas desde el menú de la aplicación como también actualizar la Base de datos.</p>
<br>
<h4>Menú App</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211158117-4c247091-8f46-4a59-9d6d-4cc2877efbb9.png" title="NSEarch GUI - Menú App"/>
<br>
<p align="justify">1. inicia la ventana de configuración de la app.</p>
<p align="justify">2. sale de la aplicación.</p>
<br>

<h4>Menú Opciones</h4>
<br>
<p align="left">
<img width="220" src="https://user-images.githubusercontent.com/77067446/211158446-2dbaa256-0df0-4fb4-adbb-68d911c1642b.png" title="NSEarch GUI - Menú Opciones"/>
<img width="320" src="https://user-images.githubusercontent.com/77067446/211213004-c8037bf2-9c23-4f72-acf1-aad038d29aa3.png" title="NSEarch GUI - Menú Opciones"/>
<img width="320" src="https://user-images.githubusercontent.com/77067446/211213166-ed69ad51-f978-4c7b-9606-16213ee71328.png" title="NSEarch GUI - Menú Opciones"/>
</p>
<br>
<p align="justify">1. Permite seleccionar el Idioma</p>
<p align="justify">2. Permite seleccionar el Tema</p>
<p align="justify">3. Activa/Desactiva Buscar al teclear</p>
<p align="justify">4. Permite seleccionar el filtro de búsqueda</p>
<p align="justify">5. Activa/Desactiva la animación al iniciar</p>
<p align="justify">6. Activa/Desactiva el título vertical en el panel scripts y favoritos</p>
<br>

<h4>Menú Pestañas</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211158545-45b08ed3-5781-44a8-b46d-fa3aa294a72a.png" title="NSEarch GUI - Menú pestañas"/>
<br>
<p align="justify">1. Activa/Desactiva la visualización de la ayuda de los scripts en múltiples pestañas</p>
<p align="justify">2. Selecciona la cantidad máxima de pestañas para visualizar la ayuda de los scripts, solo aplica cuando singleTab esta desactivada</p>
<br>

<h4>Menú Ventanas</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211158463-99ddf6da-d531-4525-9bc6-6dd2a8740d54.png" title="NSEarch GUI - Menú ventanas"/>
<br>
<p align="justify">1. Muestra/Oculta el panel scripts</p>
<p align="justify">2. Muestra/Oculta el panel favoritos</p>
<br>

<h4>Menú Acerca de</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211158478-401e3767-2ce8-4087-a50b-dc67a6d1fa08.png" title="NSEarch GUI - Menú acerca de"/>
<br>
<p align="justify">1. Acerca de la aplicación</p>
<p align="justify">2. Acerca QT 6</p>
<p align="justify">3. Actualizar la base de datos</p>
<br>

<h3 id="scriptspanel">Panel Scripts</h3>
<br>
<p align="justify">Permite visualizar los scripts NSE ordenados por categorias.</p>
<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/77067446/211213584-770c3faa-8e17-4007-9358-34f30b40ac94.png" title="NSEarch GUI - Panel Scripts" />
  <img src="https://user-images.githubusercontent.com/77067446/211213582-c6b11899-0a37-4013-a040-2182fc1a8319.png" title="NSEarch GUI - Panel Scripts" />
</p>
<br>
<p align="justify">Al hacer click derecho sobre una categoría se pueden expandir o contraer los scripts pertenecientes a esta.</p>
<br>
<h4>Agregar Script a Favoritos</h4>
<br>
<p align="justify">Al hacer click derecho sobre un script se visualiza el menú contextual, en el cual se puede seleccionar agregar a favoritos o visualizar web del script.</p>
<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/77067446/211213904-015703a8-fd4f-42f6-a899-e57dc54159e2.png" title="NSEarch GUI - Agregar Favorito" />
  <img src="https://user-images.githubusercontent.com/77067446/211213903-395bffb7-0756-40c7-ab00-d9f9732ee820.png" title="NSEarch GUI - Agregar Favorito" />
</p>
<br>

<p align="justify"></p>

<h3 id="favpanel">Panel Favoritos</h3>
<br>
<p align="justify">Permite gestionar el ranking y eliminar los scripts NSE favoritos.</p>
<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/77067446/211214216-d3c073c2-5d80-4948-99c8-e1bc1776bdb5.png" title="NSEarch GUI - Panel Favoritos" />
  <img src="https://user-images.githubusercontent.com/77067446/211214215-888067c0-0ea1-4e8d-a3d3-16957d9db1c7.png" title="NSEarch GUI - Panel Favoritos" />
  <img src="https://user-images.githubusercontent.com/77067446/211214214-660149a7-6e43-482b-9166-a17500ab721a.png" title="NSEarch GUI - Panel Favoritos" />
</p>
<br>
<p align="justify"></p>