<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cartão de Visitas - Bramex</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(180deg, #d4ffce, #ffffff);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .card {
            width: 90%;
            max-width: 800px;
            padding: 20px;
            background-color: #ffffff;
            border: 2px solid #ddd;
            border-radius: 10px;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
            position: relative;
        }

        /* Bandeiras nas laterais */
        .flag-left, .flag-right {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 80px;
            height: 80px;
            background-size: cover;
            background-position: center;
            border-radius: 50%;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        }

        .flag-left {
            left: -50px;
        }

        .flag-right {
            right: -50px;
        }

        /* Logo dentro de um círculo preto */
        .logo {
            margin: 30mm 0 10mm 0; /* Moved logo further down */
            border-radius: 50%;
            padding: 10px;
            background-color: #000;  /* Cor preta para o fundo */
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        }

        .logo img {
            max-width: 200px; /* Tamanho do logotipo */
            height: auto;
            border-radius: 50%;
        }

        .title {
            font-size: 24px;
            font-weight: bold;
            color: #2d2d2d;
            text-align: center;
            text-transform: uppercase;
        }

        .locations {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 10px;
            text-align: center;
            width: 100%;
        }

        .location-box {
            padding: 10px;
            background-color: #f9f9f9;
            border: 1px solid #ddd;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            cursor: pointer;
            text-align: center;
            transition: background-color 0.3s, transform 0.3s;
        }

        .location-box:hover {
            background-color: #e8ffe8;
            transform: translateY(-5px);
        }

        .location-box.active {
            color: white;
            transform: scale(1.05);
        }

        #map-container {
            width: 100%;
            height: 400px;
            border: 1px solid #ddd;
            border-radius: 10px;
        }

        footer {
            font-size: 12px;
            color: #777;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="card">
        <!-- Bandeiras Laterais -->
        <div class="flag-left" id="flag-country"></div>
        <div class="flag-right" id="flag-city"></div>

        <!-- Logo -->
        <div class="logo">
            <img src="logo_bramex.jpeg" alt="Bramex Logo">
        </div>

        <!-- Título -->
        <div class="title" id="title">Nossas Sucursais</div>

        <!-- Localizações -->
        <div class="locations">
            <div class="location-box active" data-lat="-23.5505" data-lng="-46.6333" data-country="br" data-city="sao-paulo">São Paulo, Brasil</div>
            <div class="location-box" data-lat="-22.9068" data-lng="-43.1729" data-country="br" data-city="rio">Rio de Janeiro, Brasil</div>
            <div class="location-box" data-lat="-34.6037" data-lng="-58.3816" data-country="ar" data-city="buenos-aires">Buenos Aires, Argentina</div>
            <div class="location-box" data-lat="-4.711" data-lng="-74.0721" data-country="co" data-city="bogota">Bogotá, Colômbia</div>
            <div class="location-box" data-lat="8.9833" data-lng="-79.5167" data-country="pa" data-city="panama">Cidade do Panamá, Panamá</div>
            <div class="location-box" data-lat="19.4326" data-lng="-99.1332" data-country="mx" data-city="cd-mexico">Cd. do México, México</div>
            <div class="location-box" data-lat="21.1619" data-lng="-86.8515" data-country="mx" data-city="cancun">Cancún, México</div>
            <div class="location-box" data-lat="20.6597" data-lng="-103.3496" data-country="mx" data-city="guadalajara">Guadalajara, México</div>
            <div class="location-box" data-lat="25.6866" data-lng="-100.3161" data-country="mx" data-city="monterrey">Monterrey, México</div>
            <div class="location-box" data-lat="34.0522" data-lng="-118.2437" data-country="us" data-city="los-angeles">Los Angeles, EUA</div>
            <div class="location-box" data-lat="40.7128" data-lng="-74.0060" data-country="us" data-city="nova-iorque">Nova Iorque, EUA</div>
            <div class="location-box" data-lat="25.7617" data-lng="-80.1918" data-country="us" data-city="miami">Miami, EUA</div>
            <div class="location-box" data-lat="28.5383" data-lng="-81.3792" data-country="us" data-city="orlando">Orlando, EUA</div>
            <div class="location-box" data-lat="32.0853" data-lng="34.7818" data-country="il" data-city="tel-aviv">Tel Aviv, Israel</div>
        </div>

        <!-- Mapa -->
        <div id="map-container"></div>

        <!-- Rodapé -->
        <footer>
            © 2024 Bramex. Todos os direitos reservados.
        </footer>
    </div>

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script>
        const map = L.map('map-container').setView([-23.5505, -46.6333], 10);  // Mapa começa em São Paulo
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            maxZoom: 18,
            attribution: '© OpenStreetMap contributors'
        }).addTo(map);

        const locations = document.querySelectorAll('.location-box');
        const title = document.getElementById('title');
        const flagCountry = document.getElementById('flag-country');
        const flagCity = document.getElementById('flag-city');

        const languageTitles = {
            br: 'Nossas Sucursais',
            ar: 'Nuestras Sucursales',
            co: 'Nuestras Sucursales',
            pa: 'Nuestras Sucursales',
            mx: 'Sucursales en México',
            us: 'Our Locations',
            il: 'מיקומים שלנו',
        };

        const flags = {
            br: 'https://flagcdn.com/w320/br.png',
            ar: 'https://flagcdn.com/w320/ar.png',
            co: 'https://flagcdn.com/w320/co.png',
            pa: 'https://flagcdn.com/w320/pa.png',
            mx: 'https://flagcdn.com/w320/mx.png',
            us: 'https://flagcdn.com/w320/us.png',
            il: 'https://flagcdn.com/w320/il.png',
        };

        // Função para atualizar o mapa e as bandeiras
        const updateLocation = (lat, lng, country, city) => {
            map.setView([lat, lng], 10);
            L.circleMarker([lat, lng], {
                radius: 8,
                color: '#0066ff',
                fillColor: '#0066ff',
                fillOpacity: 0.7
            }).addTo(map);

            title.textContent = languageTitles[country] || 'Nossas Sucursais';
            flagCountry.style.backgroundImage = `url(${flags[country]})`;
            flagCity.style.backgroundImage = `url(${flags[country]})`;
        };

        // Inicializa com a localização de São Paulo e as bandeiras do Brasil
        updateLocation(-23.5505, -46.6333, 'br', 'sao-paulo');

        locations.forEach(location => {
            location.addEventListener('click', () => {
                const lat = location.getAttribute('data-lat');
                const lng = location.getAttribute('data-lng');
                const country = location.getAttribute('data-country');
                const city = location.getAttribute('data-city');

                // Atualizar localização
                updateLocation(lat, lng, country, city);

                // Atualizar bordas laterais
                document.querySelector('.flag-left').style.backgroundColor = getComputedStyle(location).backgroundColor;
                document.querySelector('.flag-right').style.backgroundColor = getComputedStyle(location).backgroundColor;

                // Atualizar cor do botão
                locations.forEach(box => box.classList.remove('active'));
                location.classList.add('active');
            });
        });
    </script>
</body>
</html>
