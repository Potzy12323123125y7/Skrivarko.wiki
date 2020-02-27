Rapport, post-mortem
Rapporten för det här arbetet ska vara i en post-mortem form. Fokus ligger på att identifiera dina erfarenheter av arbetet, de kan vara positiva eller negativa men du ska analysera hur du arbetar med dessa så att de kan undvikas eller upprepas. Du behöver alltså skriva mer än att X gick bra och Y gick dåligt. Rapporten ska innehålla följande delar.

# Skrivarkö
## Inledning
Syftet med arbetet är att skapa en "Srivarkö" vilket är uppbyggd av en linked list, en node och en queue. Sedan var det även tänkt att ett testprogram skulle skapas, där testprogrammets uppgift var att simulera en skrivarkö. Eller så skulle testprogrammen köras för att kontrollera så att skrivarkön fungerade som tänkt. Efter att linked listen var färdig skulle skrivarkön skapas. Skrivarkön skulle innehålla boolean isEmpty(), int size(), void enqueue(String data) och String dequeue(). Målet med arbetet var att skapa en skrivarkö med hjälp av en länkad lista.

## Bakgrund
En "linked list" fungerar genom noder. Noderna har information om vad den själv är men också information om noden som är framför den. (Node.next). Det här gör det möjligt för noderna att bestå av nummer/strängar. I det här fallet så var noderna av strängar, (public class Node {    String data;). 
En "forloop" användes som gjorde det möjligt för att placera in nya nodes i den länkade listan. 
En "if-sats" gjorde det möjligt för noder att kunna tas bort. If satsen gjorde att ifall noden var tom skulle ett felmeddelande visas.
En "extend" användes för att göra det möjligt för en "class" att kunna ta kod från en annan "class". Extend användes på detta sätt "public class Queue extends LinkedList {" vilket gör det möjligt för queue classen att greppa kod från classen "Linked List". 
Först kopierades alla kod filer in i inteliJ. Sedan skrevs en forloop in i "linked list" och därefter skrevs koden för Node removeFirst. Sedan gjodes class "queue". I slutet så felkördes koden för att säkerställa så att allt fungerade som det ska. 

Här beskriver du den teknik du har använt och motiverar detta.
Berätta om ditt planeringsarbete.
Redovisa din planering och dess delar.

Positiva erfarenheter
Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.
Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.
Sammanfattning
Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.