<h1>Documentación NSEarch</h1>
<br>
<p aling="justify">A continuación encuentra una descripción de las funcionalidades de la aplicación.</p>

- <a href="#console">NSEarch Consola</a>
- <a href="#gui">NSEarch GUI</a>

<h2 id="console">Consola</h2>

La versión de consola de la aplicación tiene los siguientes comandos:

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

<h3 id="search">Buscar</h3>
<p align="justify">Permite buscar scripts NSE por nombre, autor y categoría.</p>
<br>

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org  | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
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

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
nsearch🐉️> help addfav
  Plugins de Nsearch                                            
                                                                
  Establece un script como Favorito                             
                                                                
  name     Nombre del Script                                    
                                                                
  ranking  Ranking del Script (normal, genial, super-genial)    
                                                                
  Uso      addfav name:http-ls ranking:genial                   
           o addfav name:http-ls

nsearch🐉️> addfav name:https-redirect ranking:genial
[+] https-redirect El Script se adiciono en la tabla de favoritos
```

<br>
<h3 id="modfav">Actualizar Favoritos</h3>
<p align="justify">Permite actualizar el ranking de los scripts favoritos.</p>
<br>

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
nsearch🐉️> help modfav
  Plugins de Nsearch                                               
                                                                   
  Actualiza un script Favorito                                     
                                                                   
  name        Nombre del Script                                    
                                                                   
  newranking  Ranking del Script (normal, genial, super-genial)    
                                                                   
  Uso         modfav name:http newranking:genial 

nsearch🐉️> modfav name:https-redirect newranking:super-genial
[+] https-redirect El Script fue Actualizado
```

<br>
<h3 id="delfav">Eliminar Favoritos</h3>
<p align="justify">Permite eliminar un script NSE de favoritos.</p>
<br>

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
nsearch🐉️> help delfav
  Plugins de Nsearch                            
                                                
  Elimina un script como Favorito               
                                                
  name  Nombre del Script                       
                                                
  Uso   delfav name:http-ls o delfav http-ls  

nsearch🐉️> delfav name:https-redirect
  [+] https-redirect El script se elimino de los Favoritos
```

<br>
<h3 id="showfav">Mostrar Favoritos</h3>
<p align="justify">Lista todos los favoritos.</p>
<br>

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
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

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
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

```bash
 ╭───────────────────────────────────────────────────────────────────────────╮ 
 │               _   _  _____  _____                     _                   │ 
 │              | \ | |/  ___||  ___|                   | |                  │ 
 │              |  \| |\ `--. | |__    __ _  _ __   ___ | |___               │ 
 │              | . ` | `--. \|  __|  / _` || '__| / __|| '_  |              │ 
 │              | |\  |/\__/ /| |___ | (_| || |   | (__ | | | |              │ 
 │              \_| \_/\____/ \____/  \__,_||_|    \___||_| |_|              │ 
 │                                                                           │ 
 ├───────────────────────────────────────────────────────────────────────────┤ 
 │              Version 1.0 https://bit.ly/3Rv9FNL @jjtibaquira              │ 
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
 ╰───────────────────────────────────────────────────────────────────────────╯ 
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

<h3 id="history">Historial</h3>
<p align="justify">Muestra el histórico de comandos ejecutados.</p>
<br>

<h2 id="gui">GUI</h2>
