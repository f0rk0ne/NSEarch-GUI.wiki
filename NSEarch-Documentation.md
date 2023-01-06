<h1>Nmap Script Engine Search</h1>
<br>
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