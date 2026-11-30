Vaatimus V7 ei toteutunut. Sen mukaan varaus saa päättyä täsmälleen tilan sulkemisaikaan eli klo 16:00.

Väärä rivi oli: if (tila && (kello(alku) < tila.aukeaa || kello(loppu) >= tila.sulkeutuu)) {} 
Virhe oli vertailussa >=. Kun varauksen loppuaika oli 16:00 ja tilan sulkemisaika oli 16:00, vertailu 16:00 >= 16:00 antoi tulokseksi true. Tämän vuoksi varaus hylättiin virheellisesti.

Korjasin vertailun vaihtamalla >= muotoon >. Nyt varaus hylätään vain, jos se päättyy sulkemisajan jälkeen.
Korjaus vastaa V7-vaatimusta. Testi V7: tasan sulkemiseen menee nyt läpi, koska klo 15:00–16:00 varaus hyväksytään. Korjauksen jälkeen kaikki 20 testiä menivät läpi.