<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>a{text-decoration:none;color:#464feb}</style></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><p>Voici un <strong>résumé complet et clair</strong> de la commande <strong><code>lsblk</code></strong>, très utile pour tout ingénieur système ou infrastructure comme toi :</p>
<hr>

<h2 id="commandelsblklinux">🔧 <strong>Commande <code>lsblk</code> — Linux</strong></h2>
<p>La commande <code>lsblk</code> (List Block Devices) affiche les périphériques de blocs disponibles sur le système, comme les disques durs, SSD, partitions, volumes LVM, etc.</p>
<hr>

<h3 id="syntaxedebase">📌 <strong>Syntaxe de base</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;lsblk\n&quot;}}" unfurl="true" lang="fr-fr"><code preview="Code" class="language-Shell">lsblk -p et lsblk -d
</code></pre><span></span><p></p>

<p>Affiche une arborescence des périphériques de stockage sous forme de tableau.</p>
<hr>
<h3 id="colonnespardfaut">📋 <strong>Colonnes par défaut</strong></h3>
<ul>
<li><strong>NAME</strong> : nom du périphérique (ex. <code>sda</code>, <code>sda1</code>)</li>
<li><strong>MAJ:MIN</strong> : numéro majeur et mineur du périphérique</li>
<li><strong>RM</strong> : si le périphérique est amovible (<code>1</code> = oui)</li>
<li><strong>SIZE</strong> : taille du périphérique</li>
<li><strong>RO</strong> : lecture seule (<code>1</code> = oui)</li>
<li><strong>TYPE</strong> : type (<code>disk</code>, <code>part</code>, <code>lvm</code>, etc.)</li>
<li><strong>MOUNTPOINT</strong> : point de montage (si monté)</li>
</ul>
<hr>
<h3 id="optionsutiles">🔍 <strong>Options utiles</strong></h3>

Option | Description
-- | --
-a ou --all | Affiche tous les périphériques, même ceux sans partitions
-d ou --nodeps | N'affiche pas les périphériques enfants (partitions)
-f ou --fs | Affiche les infos système de fichiers (UUID, LABEL, etc.)
-l ou --list | Affiche les périphériques sous forme de liste (non arborescente)
-n ou --noheadings | Supprime les en-têtes du tableau
-o ou --output | Permet de choisir les colonnes à afficher
-p ou --paths | Affiche les chemins complets (/dev/sda au lieu de sda)
-r ou --raw | Affiche les données brutes
-J ou --json | Format JSON (utile pour scripts)
-b ou --bytes | Affiche les tailles en octets
-e ou --exclude | Exclut certains périphériques (par numéro majeur)


<hr>
<h3 id="exemplespratiques">🧠 <strong>Exemples pratiques</strong></h3>
<h4 id="1afficherlespriphriquesavecsystmedefichiers">1. Afficher les périphériques avec système de fichiers :</h4>

<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;lsblk -f\n&quot;}}" unfurl="true" lang="fr-fr"><code preview="Code" class="language-Shell">lsblk -f
</code></pre><span></span><p></p>

<h4 id="2afficheruniquementlesdisquessanspartitions">2. Afficher uniquement les disques (sans partitions) :</h4>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;lsblk -d\n&quot;}}" unfurl="true" lang="fr-fr"><code preview="Code" class="language-Shell">lsblk -d
</code></pre><span></span><p></p>

<h4 id="3afficherlescheminscompletsetletype">3. Afficher les chemins complets et le type :</h4>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;lsblk -o NAME,TYPE,SIZE,MOUNTPOINT -p\n&quot;}}" unfurl="true" lang="fr-fr"><code preview="Code" class="language-Shell">lsblk -o NAME,TYPE,SIZE,MOUNTPOINT -p
</code></pre><span></span><p></p>

<h4 id="4formatjsonpourtraitementautomatis">4. Format JSON pour traitement automatisé :</h4>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;lsblk -J\n&quot;}}" unfurl="true" lang="fr-fr"><code preview="Code" class="language-Shell">lsblk -J
</code></pre><span></span><p></p>

<hr>
<h3 id="remarquesimportantes">⚠️ <strong>Remarques importantes</strong></h3>
<ul>
<li><code>lsblk</code> lit les infos depuis <code>/sys</code> et <code>/proc</code>, donc <strong>ne nécessite pas de privilèges root</strong> (sauf pour certaines infos comme les UUID).</li>
<li>Ne montre <strong>pas les périphériques en boucle</strong> (<code>loop</code>) par défaut, sauf avec <code>-a</code>.</li>
<li>Très utile pour diagnostiquer les montages, partitions, ou vérifier l’état des volumes LVM.</li>
</ul>
<hr>
</body>
</html>