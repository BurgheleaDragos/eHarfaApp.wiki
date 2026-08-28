<html><head></head><body><h1>eHarfa — Specificații de implementare</h1>
<blockquote>
<p>Document de specificații pentru dezvoltarea aplicației mobile <strong>eHarfa</strong>, pe baza indicațiilor primite la 12.07.2025. Aplicația este o colecție de cântări (harfă) cu funcții de căutare, organizare pe categorii, favorite și cont de utilizator.</p>
</blockquote>
<hr>
<h2>1. Identitate vizuală</h2>
<h3>1.1. Nume și iconiță</h3>
<ul>
<li><strong>Nume aplicație:</strong> eHarfa</li>
<li><strong>Iconiță:</strong> o harfă de culoare deschisă pe fundal închis (există un model de referință în documentul original)</li>
</ul>
<h3>1.2. Font</h3>
<ul>
<li><strong>Font ales: INTER</strong> — se va folosi în toată aplicația</li>
<li>Cerință generală: font ușor de citit</li>
</ul>
<h3>1.3. Teme de culoare</h3>
<ul>
<li><strong>Temă implicită (zi):</strong> text negru pe fundal crem deschis</li>
<li><strong>Temă de noapte:</strong> fundal închis cu text deschis (mai odihnitor pentru ochi)</li>
<li>Utilizatorul poate alege pachetul de culori din <strong>Setări</strong></li>
<li>Opțional: un fundal grafic frumos (de discutat cu designerul)</li>
</ul>
<hr>
<h2>2. Ecranul principal</h2>
<h3>2.1. Text de antet (partea de sus)</h3>
<ul>
<li>Textul exact nu este încă stabilit; se va folosi un text provizoriu asemănător modelului din document</li>
<li><strong>De confirmat cu clientul</strong> înainte de lansare</li>
</ul>
<h3>2.2. Bara de căutare (Search)</h3>
<p>Două moduri de căutare, comutabile dintr-un buton de setări plasat <strong>în capătul din dreapta al barei de search</strong>:</p>
<ol>
<li><strong>Căutare normală</strong> — caută doar în titlurile cântărilor</li>
<li><strong>Căutare avansată</strong> — caută atât în titluri, cât și în interiorul (versurile) cântărilor</li>
</ol>
<p><strong>Cerință de normalizare a căutării</strong> — căutarea trebuie să funcționeze fără:</p>
<ul>
<li>diacritice</li>
<li>majuscule</li>
<li>semne de punctuație</li>
</ul>
<p><em>Exemplu:</em> căutarea „slavesc pe domnul pacea mea" trebuie să găsească „Slăvesc pe Domnul, pacea mea!"</p>
<blockquote>
<p><strong>Notă de implementare:</strong> este necesară o normalizare a textului la indexare și la interogare (lowercase, eliminare diacritice și punctuație).</p>
</blockquote>
<h3>2.3. Tab-uri / categorii principale</h3>
<ul>
<li>Două tab-uri, cu <strong>swipe</strong> între ele, fiecare cu interfață proprie:
<ol>
<li><strong>„Toate cântările"</strong> — lista completă de titluri</li>
<li><strong>„Categorii"</strong> — lista celor 16 categorii tematice</li>
</ol>
</li>
</ul>
<h4>Lista celor 16 categorii (afișate cu număr în față)</h4>
<ol>
<li>Anul nou și trecerea timpului</li>
<li>Binecuvântarea copiilor</li>
<li>Botezul în apă și venirea la pocăință</li>
<li>Căsătorie</li>
<li>Cină și suferințele Domnului Isus</li>
<li>Stăruință după Duhul Sfânt</li>
<li>Evanghelizare</li>
<li>Mângâiere și îmbărbătare</li>
<li>Îndemn la veghere și pocăință</li>
<li>Înmormântare</li>
<li>Învierea și înălțarea Domnului</li>
<li>Laudă, mulțumire și bucurie</li>
<li>Nașterea Domnului</li>
<li>Predarea în slujba lui Dumnezeu</li>
<li>Revenirea Domnului și Patria cerească</li>
<li>Timpul de rugăciune</li>
</ol>
<ul>
<li>La apăsarea pe o categorie se afișează cântările aferente acelei categorii</li>
</ul>
<hr>
<h2>3. Lista de cântări (titluri)</h2>
<ul>
<li>Titlurile se afișează <strong>fără număr</strong> în față (doar titlul)</li>
<li><strong>Ordonare alfabetică automată:</strong> cântările sunt livrate de client grupate pe categorii, amestecate (nu în ordine alfabetică); <strong>aplicația trebuie să le sorteze alfabetic</strong> singură</li>
<li><strong>Densitate afișare:</strong>
<ul>
<li>implicit, scris mai mic (cu 2–3 mărimi față de modelul de referință) și spațiere redusă între rânduri</li>
<li>obiectiv: <strong>20+ cântări vizibile</strong> pe un ecran de telefon</li>
</ul>
</li>
<li><strong>Dimensiune text ajustabilă:</strong> din Setări, utilizatorul poate mări/micșora scrisul <strong>pentru toată aplicația</strong> (accesibilitate)</li>
<li><strong>Scroll:</strong>
<ul>
<li>bară de scroll în partea dreaptă</li>
<li>scroll posibil atât din bara laterală dreaptă, cât și cu swipe sus-jos direct pe conținut</li>
</ul>
</li>
<li>Apăsarea pe un titlu deschide <strong>pagina cântării</strong> (navigare spre dreapta)</li>
</ul>
<hr>
<h2>4. Pagina cântării (versuri)</h2>
<h3>4.1. Antet</h3>
<ul>
<li>Titlul cântării afișat sus</li>
<li>Buton de înapoi „ &lt; " <strong>și</strong> posibilitatea de a reveni prin swipe pe ecran</li>
</ul>
<h3>4.2. Afișarea versurilor</h3>
<ul>
<li>Versurile aliniate la <strong>marginea din stânga</strong></li>
<li><strong>Zoom cu două degete (pinch)</strong> direct pe text — fără butoane de plus/minus</li>
<li>Textul <strong>nu poate fi modificat</strong> de utilizator (read-only)</li>
<li>Scroll: bară laterală dreaptă + swipe sus-jos pe versuri</li>
</ul>
<h3>4.3. Acțiuni (zona dreapta-jos)</h3>
<ol>
<li><strong>Favorite</strong> — steluță pentru adăugarea cântării la favorite</li>
<li><strong>Share</strong> — trimiterea <strong>versurilor efective</strong> (nu a unui link) pe orice platformă: SMS, WhatsApp, Viber, iMessage etc.</li>
<li><strong>Adăugare în dosar personal</strong> — iconiță pentru adăugarea cântării curente într-unul din dosarele/categoriile personale ale utilizatorului (vezi secțiunea Cont)</li>
<li><strong>Descărcare Word</strong> — iconiță pentru descărcarea cântării în variantă editabilă <strong>.docx</strong> (clientul va furniza fișierul Word pentru fiecare cântare)</li>
</ol>
<hr>
<h2>5. Bara de navigare de jos</h2>
<p>Patru iconițe, de la stânga la dreapta:</p>
<ol>
<li><strong>„eHarfa" / „Toate cântările"</strong> — iconița aplicației (harfa); duce la ecranul principal</li>
<li><strong>„Favorite"</strong> — steluță; lista cântărilor favorite ale utilizatorului
<ul>
<li><em>De decis:</em> favoritele nu necesită neapărat cont; clientul este deschis la ambele variante (cu sau fără cont)</li>
</ul>
</li>
<li><strong>„Contul meu"</strong> — imagine sugestivă (de propus de echipa de design)
<ul>
<li>afișează toate categoriile/dosarele personale create de utilizator și cântările aferente</li>
<li>posibilitatea de a <strong>crea categorii proprii</strong>, denumite liber de utilizator, în care își adaugă ce cântări dorește</li>
</ul>
</li>
<li><strong>„Setări"</strong> — iconiță tip rotiță (model de referință în document)</li>
</ol>
<hr>
<h2>6. Cont de utilizator</h2>
<ul>
<li>Pentru funcția de <strong>dosare/categorii personale</strong> este necesar un <strong>cont de utilizator</strong> pe aplicație</li>
<li>Contul se administrează din secțiunea <strong>Setări</strong> / „Contul meu"</li>
<li><strong>Decizie deschisă:</strong> dacă și <strong>Favorite</strong> vor fi legate de cont sau vor funcționa local, fără cont</li>
</ul>
<hr>
<h2>7. Setări</h2>
<p>Secțiunea de Setări trebuie să includă:</p>
<ul>
<li><strong>Administrarea contului</strong> de utilizator</li>
<li><strong>Dimensiunea textului</strong> — aplicată în toată aplicația</li>
<li><strong>Pachetul de culori / tema</strong> — inclusiv comutarea zi (fundal deschis, text negru) / noapte (fundal închis, text deschis)</li>
<li><strong>Fontul</strong> (dacă se oferă mai multe variante; implicit INTER)</li>
<li><strong>Modul de căutare</strong> implicit (normal / avansat) — vezi §2.2</li>
<li><strong>Feedback / Sugestii:</strong> posibilitatea de a trimite un <strong>email către echipă</strong> cu sugestii (de ex. cereri de adăugare de cântări noi)</li>
</ul>
<hr>
<h2>8. Conținut și date</h2>
<ul>
<li>Cântările vor fi livrate de client <strong>grupate pe categorii, neordonate alfabetic</strong> → aplicația face sortarea alfabetică</li>
<li>Clientul va furniza <strong>fișier Word (.docx) pentru fiecare cântare</strong>, pentru funcția de descărcare</li>
<li>Setul de categorii tematice este fix (16), dar utilizatorii își pot crea categorii personale suplimentare în cont</li>
</ul>
<hr>
<h2>9. Întrebări deschise / de clarificat</h2>

# | Subiect | Detaliu
-- | -- | --
1 | Text antet ecran principal | Textul final nu este stabilit
2 | Favorite cu sau fără cont | Clientul acceptă ambele variante; de decis tehnic
3 | Iconiță „Contul meu" | De propus o imagine sugestivă
4 | Fundal grafic | Eventual un fundal decorativ realizat de designer
5 | Fonturi alternative | INTER e ales; de decis dacă se oferă și alte opțiuni în Setări


<hr>
<h2>10. Rezumat cerințe funcționale (checklist)</h2>
<ul>
<li>[ ] Căutare normală (doar titluri)</li>
<li>[ ] Căutare avansată (titluri + versuri)</li>
<li>[ ] Căutare insensibilă la diacritice, majuscule, punctuație</li>
<li>[ ] Două tab-uri cu swipe: „Toate cântările" / „Categorii"</li>
<li>[ ] 16 categorii tematice numerotate, cu listare cântări per categorie</li>
<li>[ ] Sortare alfabetică automată a titlurilor</li>
<li>[ ] Titluri fără numerotare</li>
<li>[ ] Densitate mare a listei (20+ cântări pe ecran) + text ajustabil global</li>
<li>[ ] Pagina cântării: titlu sus, back „&lt;" + swipe back</li>
<li>[ ] Versuri aliniate stânga, read-only, zoom pinch</li>
<li>[ ] Scroll din bară laterală + swipe</li>
<li>[ ] Favorite (steluță)</li>
<li>[ ] Share versuri ca text (SMS, WhatsApp, Viber, iMessage etc.)</li>
<li>[ ] Dosare/categorii personale per utilizator (necesită cont)</li>
<li>[ ] Descărcare cântare ca Word editabil</li>
<li>[ ] Bara de jos cu 4 secțiuni: eHarfa, Favorite, Contul meu, Setări</li>
<li>[ ] Teme de culoare zi/noapte + personalizabile</li>
<li>[ ] Setări: cont, text, culori, font</li>
<li>[ ] Feedback prin email din aplicație</li>
</ul>

Document original:

[Indicații eHarfa - 12.07.2025.docx](https://github.com/user-attachments/files/31576980/Indica.ii.eHarfa.-.12.07.2025.docx)
</body></html>
