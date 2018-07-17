Welcome to the back-end wiki!
import htmlfile
         
fantasy_html = htmlfile.HtmlFile('C:\\Stories\\Fantasy\\archive.html')
fantasy_html.extractall('C:\\Library\\Stories\\Fantasy')
 
fantasy_html.close()