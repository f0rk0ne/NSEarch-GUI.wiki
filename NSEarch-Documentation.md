<h1>Nmap Script Engine Search</h1>
<br>
<p align="justify">Is a fork for NSEarch app written by <a href="https://github.com/jtibaquira/nsearch">Jacobo Tibaquira</a> of <a href="https://www.dragonjar.org">DragonJAR</a> community, now includes a Graphical Interface and new commands.
</p>
<p aling="justify">Next you could find app features description.</p>

- <a href="#console">NSEarch Console</a>
- <a href="#gui">NSEarch GUI</a>

<h2 id="console">Console</h2>
<br>
<h3>Run</h3>

Start NSEarch in console mode.

```
./nsearch
or
source NSEarchEnv/bin/activate
python3.x nsearch.py
deactivate
```

When update command is executed or in some Nmap scans it's neccesary init application with root privileges.

```
./nsearch_root
or
sudo -E env PATH=$PATH ./nsearch
```

<br>
Application commands in console mode:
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

<h3 id="search">Search</h3>
<p align="justify">Search NSE scripts by name, author and categories.</p>
<br>

```
nsearch🐉️> help search
 Nsearch Plugins                                              
                                                               
  Search scripts                                               
                                                               
  name      Search by script's name                            
                                                               
  category  Search by category                                 
                                                               
  author    Search by author                                   
                                                               
  Usage     search name:http or search http                    
            search category:exploit                            
            search author:fyodor                               
            search name:http category:exploit author:fyodor   

nsearch🐉️> search name:https
                                                   
                            Results for name:https                             
                                                                               
                                                                               
   289. https-redirect                 309. ip-https-discover                  
                                                                               
                                                                               
Do you want to display some script (0 exit/scriptid ): 
```

<br>
<h3 id="addfav">Add Favorite</h3>
<p align="justify">Add a script to favorites with a ranking.</p>
<br>

```
nsearch🐉️> help addfav
  Nsearch Plugins                                          
                                                           
  Set favorite script                                      
                                                           
  name     Name of the Script                              
                                                           
  ranking  Set the ranking (normal, great, super-great)    
                                                           
  Usage    addfav name:http-ls ranking:great               
           or addfav name:http-ls 

nsearch🐉️> addfav name:https-redirect ranking:genial

[+] The Script https-redirect was added successfully
```

<br>
<h3 id="modfav">Update Favorite</h3>
<p align="justify">Allows change favorite ranking.</p>
<br>

```
nsearch🐉️> help modfav
    Nsearch Plugins                                             
                                                              
  Update favorite script                                      
                                                              
  name        Name of the Script                              
                                                              
  newranking  Set the ranking (normal, great, super-great)    
                                                              
  Usage       modfav name:http newranking:great 

nsearch🐉️> modfav name:https-redirect newranking:super-genial

  [+] The Script https-redirect was updated successfully
```

<br>
<h3 id="delfav">Delete Favorite</h3>
<p align="justify">Delete a script from favorites.</p>
<br>

```
nsearch🐉️> help delfav
  Nsearch Plugins                                 
                                                  
  Unset favorite script                           
                                                  
  name   Name of the Script                       
                                                  
  Usage  delfav name:http-ls or delfav http-ls     

nsearch🐉️> delfav name:https-redirect

  [+] The Script https-redirect was removed successfully
```

<br>
<h3 id="showfav">Show Favorites</h3>
<p align="justify">Shows all favorites.</p>
<br>

```
nsearch🐉️> help showfav
    Nsearch Plugins                                          
                                                           
  Display the favorites scripts                            
                                                           
  name     Name of the Script                              
                                                           
  ranking  Set the ranking (normal, great, super-great)    
                                                           
  Usage    showfav name:http-ls or showfav http-ls         
           showfav ranking:great                           
           showfav name:http ranking:great   

nsearch🐉️> showfav
  Name              Ranking
                                          
  acarsd-info       normal        ⭐️      
                                          
  afp-serverinfo    normal        ⭐️      
                                          
  https-redirect    normal        ⭐️      
                                          
  smb-system-info   great        ⭐️⭐️    
                                          
  weblogic-t3-info  super-great  ⭐️⭐️⭐️ 
```

<br>
<h3 id="showcat">Show Categories</h3>
<p align="justify">Shows all categories and tools in a category.</p>
<br>

```
nsearch🐉️> help showcat
  Nsearch Plugins                               
                                                
  Show categories and allows view scripts help  
                                                
  id      Script id                             
                                                
  name    Name of the Script                    
                                                
  Usage   showcat                               
          showcat id:1 or showcat 1             
          showcat name:auth or showcat auth     

nsearch🐉️> showcat
   🐉️ Categories                                                               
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
                                                                               
Do you want to display some category (0 exit/catid): 6

                                                  🐉️ dos 🐉️                                                  
                                                                                                             
                                                                                                             
   28. broadcast-avahi-dos           240. http-slowloris                316. ipv6-ra-flood                   
                                                                                                             
   480. smb-flood                    490. smb-vuln-conficker            492. smb-vuln-cve2009-3103           
                                                                                                             
   493. smb-vuln-ms06-025            494. smb-vuln-ms07-029             495. smb-vuln-ms08-067               
                                                                                                             
   496. smb-vuln-ms10-054            499. smb-vuln-regsvc-dos                                                
                                                                                                             
                                                                                                             
Do you want to display some script (0 exit/scriptid ):
```

<br>

<h3 id="doc">Doc</h3>
<p align="justify">Shows NSE scripts help.</p>
<br>

```
nsearch🐉️> help doc
  Nsearch Plugins                                  
                                                   
  Displays the documentation of a selected script  
                                                   
  Usage    doc <script's name including>        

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
<h3 id="update">Update</h3>
<p align="justify">Updates Application Database and download NSE scripts missing.</p>
<br>

```
nsearch🐉️> help update
  Nsearch Plugins                                        
                                                         
  Update database or download new NSE scripts            
                                                         
  db       Check database updates                        
                                                         
  scripts  Download missing NSE scripts from nmap.org    
                                                         
  Usage    update db or update scripts                   
                                            

nsearch🐉️> update db
                                                                                                                
   The DB is updated ! 

nsearch🐉️> update scripts

  There isn't scripts to download !  
```

<br>
<h3 id="run">Run</h3>
<p align="justify">Executes Nmap scans based in yaml templates.</p>

<h4>Template</h4>
<br>
<p align="justify">To create a Nmap template, just create a file and assign the same name to main yaml item, the arguments item contains all params to start a Nmap scan.</p>

default.yaml
```
default:
  arguments: '-sV -p1-5000'
```

```
nsearch🐉️> help run
  Nsearch Plugins                                                   
                                                                    
  Run nmap with the templates                                       
                                                                    
  net        Target                                                 
                                                                    
  template   Name of the template                                   
                                                                    
  templates  Check and list template files                          
                                                                    
  Usage      run net:127.0.0.1 template:default or run templates  

nsearch🐉️> run templates

  File                    Template  Status  Arguments                                                        
                                                                                                             
  templates/default.yaml  default   👍      -sV -p1-5000                                                     
                                                                                                             
  templates/http.yaml     http      👍      -sV -p http --script "(http-*) and not (http-slowloris or
                                            http-brute)"
                                                     
  templates/ping.yaml     ping      👍      -sn -v
                                                                                                             
  templates/ssh.yaml      ssh       👍      -sV -p ssh --script ssh2-enum-algos

  Total file(s) 4  
  
nsearch🐉️> run net:localhost template:default

                                          Scan results for localhost                                          
                                                                                                             
  Nmap Version 7.70                                                                                          
  /usr/bin/nmap -v -oX - -sV -p1-5000 localhost                                                              
                                                                                                             
                                                                                                             
  Host:  127.0.0.1                                                                                           
  Name:localhost Type:user                                                                                   
  State:up Reason:syn-ack ttl:0                                                                              
                                                                                                             
  protocol  Port  State  Reason   ttl  Service  Service Product  cpe                                         
  tcp       80    open   syn-ack  0    http                                                                  
                                                                                                             
  Nmap done at Fri Jan  6 18:33:23 2023; 1 IP address (1 host up) scanned in 7.15 seconds                    
  Start time: Fri Jan  6 18:33:16 2023
  End time: Fri Jan  6 18:33:23 2023
  Elapsed: 7.15
```

<br>
<h3 id="history">History</h3>
<p align="justify">Shows command history.</p>
<br>

```
nsearch🐉️> history

   1. search name:https                                                         
                                                                                
   2. addfav name:https-redirect ranking:great                                 
                                                                                
   3. modfav name:https-redirect newranking:super-great                        
                                                                                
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
                                                                                                                                    
Do you want to execute some command ?(0 exit/histid): 
```

<br>
<h3 id="last">last</h3>
<p align="justify">Executes  last command.</p>
<br>
<h3 id="clear">Clear</h3>
<p align="justify">Clears console output.</p>
<br>

<h2 id="gui">GUI</h2>

<br>
<p align="justify">Graphical interface allows users the posibility of see and manage scripts and favorites in a window.</p>
<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/77067446/211228409-d7f6ca3f-d843-4565-b2c1-c0c4e03e228b.png" title="NSEarch GUI"/>
</p>
<br>
<h3 id="configuration">Configuration</h3>
<br>
<p align="justify">GUI was written with PySide6, thus is posible configure some options to obtain more interface personalization level.</p>
<br>
<p align="center">
    <img title="NSEarch GUI - Configuration" src="https://user-images.githubusercontent.com/77067446/211354433-951f7c24-158a-4519-8c47-8ed2e4fe4f2e.png"/>
</p>
<br>
<p align="justify">Interface Configuration Options.</p>
<br>

1. Configure language
2. Configure theme
3. Active search on key pressed
4. Select search option
5. Active splash screen animation
6. Configure panel title position
7. View NSE scripts in a single tab
8. Select tab count to view NSE scripts help

<br>
<h3>Menus</h4>
<p align="justify">Configuration options could be modify from app menu and update database too.</p>
<br>
<h4>App Menu</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211354734-5079da2e-f4ed-4660-8c72-2f1c660c702a.png" title="NSEarch GUI - Menu App"/>
<br>
<p align="justify">1. Starts app configuration window.</p>
<p align="justify">2. Quit application.</p>
<br>

<h4>Options Menu</h4>
<br>
<p align="left">
<img width="260" src="https://user-images.githubusercontent.com/77067446/211355184-9f5b5936-182f-4007-af0d-884bb7075ffb.png" title="NSEarch GUI - Menu Options"/>
<img width="310" src="https://user-images.githubusercontent.com/77067446/211355861-45686075-e129-4133-9e0f-e3eea2c644c0.png" title="NSEarch GUI - Menu Options"/>
<img width="310" src="https://user-images.githubusercontent.com/77067446/211355179-660a70f6-f025-4b5b-9352-143a2cb1649f.png" title="NSEarch GUI - Menu Options"/>
</p>
<br>
<p align="justify">1. Allows select language</p>
<p align="justify">2. Allows select theme</p>
<p align="justify">3. Enable/Disable search on key pressed</p>
<p align="justify">4. Allows select search filter</p>
<p align="justify">5. Enable/Disable animation at application startup</p>
<p align="justify">6. Enable/Disable panel vertical title</p>
<br>

<h4>Tabs Menu</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/213586266-30789ad0-86ff-4272-84d0-8acdc1f4f227.png" title="NSEarch GUI - Menu tabs"/>
<br>
<p align="justify">1. Enable/Disable script help view in multiple tabs</p>
<p align="justify">2. Select maximum tabs to view scripts help, applies when singleTab is disabled</p>
<br>

<h4>Windows Menu</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211356382-73f7e733-0160-48f0-8a38-b8ac236c4f19.png" title="NSEarch GUI - Menu windows"/>
<br>
<p align="justify">1. Show/Hide script panel</p>
<p align="justify">2. Show/Hide favorites panel</p>
<br>

<h4>About Menu</h4>
<br>
<img src="https://user-images.githubusercontent.com/77067446/211356485-b6532f60-b7bf-42b3-b4e0-b1e02fcc35d7.png" title="NSEarch GUI - Menu about"/>
<br>
<p align="justify">1. About Application</p>
<p align="justify">2. About QT 6</p>
<p align="justify">3. Update Database</p>
<br>

<h3 id="scriptspanel">Scripts panel</h3>
<br>
<p align="justify">Allows view NSE scripts ordered by categories.</p>
<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/77067446/211229792-878c636a-74ac-4978-b65f-30bb6bb4bdd0.png" title="NSEarch GUI - Scripts Panel" />
  <img src="https://user-images.githubusercontent.com/77067446/211229794-ac089972-59a7-4d7f-b6b7-596abbfbc6a2.png" title="NSEarch GUI - Scripts Panel" />
</p>
<br>
<p align="justify">On right clicks over a category, shows menu expand and collapse category.</p>
<br>
<h4>Add Favorite</h4>
<br>
<p align="justify">On right clicks over a script, could select add to favorites or visit script webpage.</p>
<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/77067446/211230712-269c566b-0a56-4ebc-b5d8-db08d1677e37.png" title="NSEarch GUI - Add Favorite" />
  <img src="https://user-images.githubusercontent.com/77067446/211230714-3fc47bda-557e-4f78-900d-a0955cb9265d.png" title="NSEarch GUI - Add Favorite" />
</p>
<br>

<h3 id="favpanel">Favorites Panel</h3>
<br>
<p align="justify">Allows manage favorites ranking and delete favorite NSE scripts.</p>
<br>
<p align="center">
  <img width="290" src="https://user-images.githubusercontent.com/77067446/211232199-cd38e1b3-554c-4bd4-962d-25ce5e633549.png" title="NSEarch GUI - Favorites Panel" />
  <img width="290" src="https://user-images.githubusercontent.com/77067446/211232395-decd71a3-75ab-4ebf-8a1a-41ebe8aa63de.png" title="NSEarch GUI - Favorites Panel" />
  <img width="290" src="https://user-images.githubusercontent.com/77067446/211232197-2f00c7f8-c02e-4888-8196-9650911f06c5.png" title="NSEarch GUI - Favorites Panel" />
</p>