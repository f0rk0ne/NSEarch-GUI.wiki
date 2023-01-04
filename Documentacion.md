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
 │              Email:🙎jko@dragonjar.org | 🙎www.dragonjar.org              │ 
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

<h3 id="showfav">Mostrar Favoritos</h3>
<p align="justify">Lista todos los favoritos.</p>
<br>

<h3 id="showcat">Mostrar Categorías</h3>
<p align="justify">Lista las categorías y muestra los scripts pertenecientes a estas.</p>
<br>

<h3 id="doc">Doc</h3>
<p align="justify">Muestra la ayuda del script NSE.</p>
<br>

<h3 id="update">Actualizar</h3>
<p align="justify">Permite Actualizar la Base datos o descargar los scripts NSE faltantes de la web <a href="https://www.nmap.org" target="_blank">Nmap</a>.</p>
<br>

<h3 id="history">Historial</h3>
<p align="justify">Muestra el histórico de comandos ejecutados.</p>
<br>

<h2 id="gui">GUI</h2>
