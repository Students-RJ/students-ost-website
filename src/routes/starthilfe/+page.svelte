<NavBar/>

<section class="default-section">
    <div class="default-container">

        <h1>Starthilfe</h1>

        <p class="intro">Zu Beginn deines Studiums ist vieles neu und man erhält viele Informationen auf einen Schlag.
            Damit du dir
            nicht alles merken musst, haben wir dir hier die wichtigsten Infos, welche du immer wieder brauchst,
            zusammengefasst. Die Angaben basieren auf dem offiziellen <a href="https://wiki.ost.ch" target="_blank"
                                                                         rel="noopener">OST Wiki</a> und <a
                    href="https://www.ost.ch" target="_blank" rel="noopener">ost.ch</a>.</p>

        <h2>Dein OST-Account</h2>
        <ul>
            <li>Beim <strong>ersten Login</strong> richtest du die <strong>Multi-Faktor-Authentifizierung (MFA)</strong>
                ein und änderst danach sofort dein Initial-Passwort.
            </li>
            <li>Verknüpfe deine <strong>SWITCH edu-ID</strong> mit deinem Account – damit loggst du dich z. B. in Moodle
                ein.
            </li>
            <li>Schritt-für-Schritt-Anleitung: <a href="https://wiki.ost.ch/display/ES" target="_blank" rel="noopener">«In
                6 Schritten in die OST»</a> im OST ICT-Wiki.
            </li>
            <li>Login-Probleme? Ticket auf <a href="https://ict-support.ost.ch" target="_blank" rel="noopener">ict-support.ost.ch</a>
                oder Mail an <a href="mailto:ict-support@ost.ch">ict-support@ost.ch</a>.
            </li>
        </ul>

        <h2>Wichtigste Plattformen</h2>
        <div class="link-grid">
            {#each platforms as platform}
                <a class="link-card" href={platform.url} target="_blank" rel="noopener">
                    <span class="link-name">{platform.name}</span>
                    <span class="link-desc">{platform.desc}</span>
                </a>
            {/each}
        </div>

        <h2>WLAN, VPN &amp; Drucken</h2>
        <ul>
            <li>WLAN auf dem Campus: <strong>eduroam</strong> – kostenlos und funktioniert auch an anderen Hochschulen
                weltweit.
            </li>
            <li>Von zuhause auf OST-Dienste zugreifen: <strong>VPN</strong> (FortiClient).</li>
            <li>Drucken, Kopieren und Scannen: mit deinem <strong>Badge</strong>, Guthaben vorgängig aufladen.</li>
            <li>Anleitungen dazu: <a href="https://wiki.ost.ch" target="_blank" rel="noopener">OST ICT-Wiki</a>.</li>
        </ul>

        <h2>Stundenplan, Prüfungen &amp; Noten</h2>
        <ul>
            <li><a href="https://unterricht.ost.ch" target="_blank" rel="noopener">unterricht.ost.ch</a> – dein
                Stundenplan, Module, Termine und Noten an einem Ort.
            </li>
            <li>Semesterstart, unterrichtsfreie Zeit und Prüfungsphasen: <a
                    href="https://www.ost.ch/de/studium/semesterdaten" target="_blank" rel="noopener">Semesterdaten auf
                ost.ch</a>.
            </li>
        </ul>

        <h2>Bibliothek</h2>
        <ul>
            <li>Katalog, Ausleihe und Verlängern: <a href="https://swisscovery.ch" target="_blank" rel="noopener">swisscovery</a>.
            </li>
            <li>Bibliothek Campus Rapperswil (Öffnungszeiten, E-Medien, Recherche): <a
                    href="https://www.ost.ch/de/die-ost/campus/campus-rapperswil-jona/bibliothek" target="_blank"
                    rel="noopener">ost.ch</a>.
            </li>
        </ul>

        <h2>Campus Rapperswil</h2>
        <ul>
            <li>Der Campus liegt <strong>direkt am Bahnhof Rapperswil</strong> – mit der S-Bahn bist du in wenigen
                Minuten dort. Parkplätze gibt es auf dem Campus keine.
            </li>
            <li>Gebäudezutritt mit der CampusCard: <strong>täglich 05:00–23:59 Uhr</strong>.</li>
            <li>Essen: Mensa «Pier 2» am See und Snackbar im Hauptgebäude, bezahlen mit dem Badge – Speiseplan und
                Öffnungszeiten auf <a href="https://www.restaurant-ost.ch" target="_blank" rel="noopener">restaurant-ost.ch</a>.
            </li>
        </ul>

        <h2>Badge</h2>
        <p>Du kannst ganz einfach über die OST-App dein Guthaben auf deinem Badge abfragen.

            Deinen Badge kannst du im neuen Semester bei den Hochschuldiensten validieren lassen. Das Gerät findest du
            vor dem Schalter der Hochschuldienste.

            Wenn du deinen Badge mit dem VSHSR-Kleber verloren hast, kannst du uns eine E-Mail schreiben und du bekommst
            einen neuen, kostenlosen Kleber.

            Der Ersatz deines Badge kostet CHF 20.-</p>

        <h2>Hilfe &amp; offizielle Infos</h2>
        <ul>
            <li>Studienstart am Campus Rapperswil-Jona: <a
                    href="https://www.ost.ch/de/die-ost/campus/campus-rapperswil-jona/studienstart-am-campus-rapperswil-jona"
                    target="_blank" rel="noopener">ost.ch</a></li>
            <li>Studienadministration Rapperswil: <a href="mailto:studienadministration-rj@ost.ch">studienadministration-rj@ost.ch</a>,
                +41 58 257 41 11
            </li>
            <li>ICT-Support: <a href="https://ict-support.ost.ch" target="_blank" rel="noopener">ict-support.ost.ch</a>
            </li>
        </ul>

    </div>
</section>

<Footer/>


<script lang="ts">
	import Footer from '#lib/components/Footer.svelte'
	import NavBar from '#lib/components/NavBar.svelte'

	const platforms = [
		{
			name: 'Moodle',
			desc: 'Kurse, Lernmaterialien und Abgaben',
			url: 'https://moodle.ost.ch'
		},
		{
			name: 'OST-Infoportal',
			desc: 'Intranet mit News, Dokumenten und Ansprechpersonen',
			url: 'https://intranet.ost.ch'
		},
		{
			name: 'unterricht.ost.ch',
			desc: 'Stundenplan, Module, Termine und Noten',
			url: 'https://unterricht.ost.ch'
		},
		{
			name: 'Evento',
			desc: 'Anmeldung zu Veranstaltungen',
			url: 'https://evento.ost.ch'
		},
		{
			name: 'E-Mail',
			desc: 'Microsoft 365 / Outlook mit deinem OST-Account',
			url: 'https://outlook.office.com'
		},
		{
			name: 'Semesterdaten',
			desc: 'Semesterstart, Ferien und Prüfungsphasen',
			url: 'https://www.ost.ch/de/studium/semesterdaten'
		},
		{
			name: 'Semester Scheduler',
			desc: 'Die einzelnen Semester mit zu belegenden Modulen planen',
			url: 'https://lost.university'
		},
		{
			name: 'Studentenportal',
			desc: 'Webseite mit Zusammenfassungen und alten Prüfungen, Zitaten, Bewertungen für Dozenten und anstehende Events.',
			url: 'https://studentenportal.ch'
		}
	]
</script>


<style>

    h1 {
        font-family: "Jumbox", sans-serif;
        font-size: 40px;
    }

    h2 {
        font-family: "Jumbox", sans-serif;
        font-size: 32px;
        margin-top: 20px;
    }

    .intro {
        margin-top: 10px;
    }

    ul {
        margin-top: 8px;
        padding-left: 20px;
    }

    li {
        margin-top: 4px;
    }

    li::marker {
        color: var(--accent-color);
    }

    p a, li a {
        text-decoration: underline;
    }

    .link-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        grid-gap: 20px;
        margin-top: 12px;
    }

    .link-card {
        display: flex;
        flex-direction: column;
        gap: 4px;
        padding: 14px 18px;
        background-color: white;
        border: var(--default-border);
        transition-duration: 300ms;
    }

    .link-card:hover {
        transform: translate(-6px, -6px);
        box-shadow: 6px 6px var(--accent-color);
    }

    .link-name {
        font-weight: 700;
        font-size: 14pt;
    }

    .link-desc {
        font-size: 10pt;
    }

    @media (max-width: 600px) {

        h1 {
            font-size: 32px;
        }

        h2 {
            font-size: 24px;
        }

        .link-grid {
            grid-template-columns: 1fr;
        }

    }

</style>
