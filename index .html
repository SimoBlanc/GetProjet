<?php
session_start();

// Redirection si l'utilisateur n'est pas connecté
if (!isset($_SESSION['user_id'])) {
    header('Location: login.php');
    exit();
}
?>

<!DOCTYPE html>

<html lang="fr">

<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta name="description" content="">
    <meta name="author" content="">

    <title>Gestion des Projets</title>

    <!-- Favicon -->
    <link rel="icon" type="image/x-icon" href="icone/carto1.png" />

    <!-- Librairies externes -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />

    <!-- Fonts et styles -->
    <link href="vendor/fontawesome-free/css/all.min.css" rel="stylesheet">
    <link href="css/sb-admin-2.min.css" rel="stylesheet">

</head>

<body id="page-top">

<?php include 'includes/header.php'; ?>
<?php include 'includes/sidebar.php'; ?>
<?php include 'includes/topbar.php'; ?>

    <!-- Begin Page Content -->
    <div class="container-fluid">

    <!-- Page Heading -->
    <div class="d-sm-flex align-items-center justify-content-between mb-0">
            <h1 class="h3 mb-0 text-gray-800"></h1>
    </div>

    <!-- Content Row -->
        <div class="row">

    <!-- Reporting Total Projets-->
        <div class="col-xl-3 col-md-6 mb-0">
            <div class="card h-100 border-left-success shadow">
                <div class="card-body d-flex flex-column">
                    <div class="row no-gutters align-items-center">
                        <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-success text-uppercase mb-1">
                                    Total Projets
                        </div>
                        <div class="h5 mb-0 font-weight-bold text-black-300">
                                    <?php
                                    // Connexion à la base de données
                                    $host = 'localhost';
                                    $db = 'gprojet';
                                    $user = 'root';
                                    $pass = '';
                                    $charset = 'utf8mb4';

                                    $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
                                    $options = [
                                        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                                        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                                    ];

                                    try {
                                        $pdo = new PDO($dsn, $user, $pass, $options);

                                        // Requête pour compter les projets
                                        $sql = "SELECT COUNT(id) AS total FROM projets";
                                        $stmt = $pdo->query($sql);
                                        $row = $stmt->fetch();

                                        echo '<h5>' . htmlspecialchars($row['total']) . '</h5>';
                                    } catch (PDOException $e) {
                                        echo '<span class="text-danger">Erreur : ' . htmlspecialchars($e->getMessage()) . '</span>';
                                    }
                                    ?>
                        </div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-clipboard-list fa-2x text-black-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Reporting Total Budgets-->
    <div class="col-xl-3 col-md-6 mb-0">
        <div class="card h-100 border-left-primary shadow">
            <div class="card-body d-flex flex-column">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-primary text-uppercase mb-1">
                            Total Budgets
                        </div>
                        <div class="h5 mb-0 font-weight-bold text-black-300">
                            <?php
                            // Connexion à la base de données
                            $host = 'localhost';
                            $db = 'gprojet';
                            $user = 'root';
                            $pass = '';
                            $charset = 'utf8mb4';

                            $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
                            $options = [
                                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                            ];

                            try {
                                $pdo = new PDO($dsn, $user, $pass, $options);

                                // Requête pour calculer la somme du budget
                                $sql = "SELECT SUM(budget) AS total_budget FROM projets";
                                $stmt = $pdo->query($sql);
                                $row = $stmt->fetch();

                                // Affichage du résultat ou 0 si null
                                $totalBudget = $row['total_budget'] ?? 0;
                                echo "<h5>" . number_format($totalBudget, 2, ',', ' ') . "</h5>";
                            } catch (PDOException $e) {
                                echo "<span class='text-danger'>Erreur de connexion : " . htmlspecialchars($e->getMessage()) . "</span>";
                            }
                            ?>
                        </div>
                    </div>
                    <div class="col-auto">
                        <span class="fa-2x text-black-300">Dhs</span>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Avancement budgétaire-->
    <?php
    // Connexion à la base de données
    $host = 'localhost';
    $db   = 'gprojet';
    $user = 'root';
    $pass = '';
    $charset = 'utf8mb4';

    $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
    $options = [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ];

    try {
        $pdo = new PDO($dsn, $user, $pass, $options);

        // Requête pour calculer la réalisation budgétaire
        $sql = "SELECT SUM(BudgetR)/SUM(Budget) AS reel_budget FROM projets";
        $stmt = $pdo->query($sql);
        $row = $stmt->fetch();

        // Calcul du pourcentage
        $reelBudgetPourcentage = $row['reel_budget'] * 100;

    } catch (PDOException $e) {
        $reelBudgetPourcentage = 0;
        $error = "Erreur : " . $e->getMessage();
    }
    ?>

    <div class="col-xl-3 col-md-6 mb-0">
        <div class="card h-100 border-left-info shadow">
            <div class="card-body d-flex flex-column">
                <div class="row no-gutters align-items-center">
                    <div class="col mr-2">
                        <div class="text-xs font-weight-bold text-info text-uppercase mb-1">% Réalisation Budgétaire</div>
                        <div class="row no-gutters align-items-center">
                            <div class="col-auto">
                                <div class="h5 mb-0 mr-3 font-weight-bold text-black-300">
                                    <?= number_format($reelBudgetPourcentage, 0, ',', ' ') ?> %
                                </div>
                            </div>
                            <div class="col">
                                <div class="progress progress-sm mr-2">
                                    <div class="progress-bar bg-info" role="progressbar"
                                        style="width: <?= $reelBudgetPourcentage ?>%;"
                                        aria-valuenow="<?= $reelBudgetPourcentage ?>" aria-valuemin="0" aria-valuemax="100">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col-auto">
                        <i class="fas fa-coins fa-2x text-black-300"></i>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Avancement physique-->
    <?php
    // Connexion à la base de données
    $host = 'localhost';
    $db   = 'gprojet';
    $user = 'root';
    $pass = '';
    $charset = 'utf8mb4';

    $dsn = "mysql:host=$host;dbname=$db;charset=$charset";
    $options = [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ];

    try {
        $pdo = new PDO($dsn, $user, $pass, $options);

        // Requête pour calculer la réalisation physique
        $sql = "SELECT SUM(RéseauR)/SUM(Réseau) AS reel_Réseau FROM projets";
        $stmt = $pdo->query($sql);
        $row = $stmt->fetch();

        // Calcul du pourcentage
        $reelRéseauPourcentage = $row['reel_Réseau'] * 100;

    } catch (PDOException $e) {
        $reelRéseauPourcentage = 0;
        $error = "Erreur : " . $e->getMessage();
    }
    ?>

        <div class="col-xl-3 col-md-6 mb-0">
            <div class="card h-100 border-left-warning shadow">
                <div class="card-body d-flex flex-column">
                    <div class="row no-gutters align-items-center">
                        <div class="col mr-2">
                            <div class="text-xs font-weight-bold text-warning text-uppercase mb-1">% Réalisation Physique</div>
                            <div class="row no-gutters align-items-center">
                                <div class="col-auto">
                                    <div class="h5 mb-0 mr-3 font-weight-bold text-black-300">
                                        <?= number_format($reelRéseauPourcentage, 0, ',', ' ') ?> %
                                    </div>
                                </div>
                                <div class="col">
                                    <div class="progress progress-sm mr-2">
                                        <div class="progress-bar bg-warning" role="progressbar"
                                            style="width: <?= $reelRéseauPourcentage ?>%;"
                                            aria-valuenow="<?= $reelRéseauPourcentage ?>" aria-valuemin="0" aria-valuemax="100">
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="col-auto">
                            <i class="fas fa-hammer fa-2x text-black-300"></i>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    <!-- Carte des projets -->

    <?php
    // Connexion à la base de données
    $host = 'localhost';
    $db = 'gprojet';
    $user = 'root';
    $pass = '';

    try {
        $pdo = new PDO("mysql:host=$host;dbname=$db;charset=utf8", $user, $pass);
        $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    } catch (PDOException $e) {
        die("Erreur de connexion : " . $e->getMessage());
    }

    // Requête SQL : récupérer les données nécessaires
    $sql = "SELECT Localisation, Métier AS Metier, Nom, DateD, DateF, Budget , Responsable
            FROM projets 
            WHERE Localisation IS NOT NULL AND Localisation != ''";
    $stmt = $pdo->prepare($sql);
    $stmt->execute();
    $data = $stmt->fetchAll(PDO::FETCH_ASSOC);
    ?>

    <!-- Transfert des données PHP vers JavaScript -->
    <script>
        const projets = <?= json_encode($data, JSON_HEX_TAG | JSON_HEX_APOS | JSON_HEX_AMP | JSON_HEX_QUOT | JSON_UNESCAPED_UNICODE) ?>;
    </script>

                <!-- Map Container -->
                    <div class="card-body position-relative">
                        <div id="map" class="w-100" style="height: 500px; border-radius: .5rem; border: 1px solid #dee2e6;"></div>
                    </div>

<!-- LEAFLET MAP SCRIPT -->
<script>
document.addEventListener("DOMContentLoaded", function () {
    const localisationInput = document.getElementById('Localisation');
    const submitBtn = document.getElementById('submitBtn');

    // 🔹 Gestion du bouton de soumission
    if (submitBtn && localisationInput) {
        localisationInput.addEventListener('input', () => {
            submitBtn.disabled = localisationInput.value.trim() === '';
        });
    }

    let selectedMarker = null;
 const map = L.map('map').setView([33.5731, -7.5898], 12); // Casablanca

    // 🔹 Couches de base
    const osmLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    const satelliteLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
        attribution: 'Tiles &copy; Esri'
    });

    const terrainLayer = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap contributors, SRTM | &copy; OpenTopoMap (CC-BY-SA)'
    });

    const baseLayers = {
        "OpenStreetMap": osmLayer,
        "Satellite": satelliteLayer,
        "Terrain": terrainLayer
    };

    L.control.layers(baseLayers, null, { position: 'topright' }).addTo(map);
    L.control.scale({ position: 'bottomleft' }).addTo(map);

    // 🔹 Icône par défaut pour le marqueur sélectionné
    const modernIcon = L.icon({
        iconUrl: 'https://cdn.jsdelivr.net/gh/pointhi/leaflet-color-markers@master/img/marker-icon-red.png',
        shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-shadow.png',
        iconSize: [25, 41],
        iconAnchor: [12, 41],
        popupAnchor: [1, -34],
        shadowSize: [41, 41]
    });

    // 🔹 Si une localisation est déjà définie
    if (localisationInput && localisationInput.value) {
        const [lat, lng] = localisationInput.value.split(',').map(Number);
        if (!isNaN(lat) && !isNaN(lng)) {
            selectedMarker = L.marker([lat, lng], {
                icon: modernIcon,
                draggable: true
            }).addTo(map)
            .bindPopup("📍 Emplacement existant").openPopup();

            map.setView([lat, lng], 13);

            selectedMarker.on('dragend', function () {
                const position = selectedMarker.getLatLng();
                localisationInput.value = `${position.lat},${position.lng}`;
            });
        }
    }

    // 🔹 Fonction pour obtenir une couleur selon le métier
    function getColorByMetier(metier) {
        switch (metier) {
            case 'Eau Potable': return '#0000FF';
            case 'Assainissement': return '#008000';
            case 'Eclairage Public': return '#FFA500';
            case 'Electricité': return '#FF0000';
            default: return '#9C27B0';
        }
    }

    // 🔹 Fonction pour obtenir une icône selon le métier
    function getIconClass(metier) {
        switch (metier) {
            case 'Eau Potable': return 'fa-solid fa-droplet';
            case 'Assainissement': return 'fa-solid fa-water';
            case 'Electricité': return 'fa-solid fa-plug';
            case 'Eclairage Public': return 'fa-solid fa-lightbulb';
            default: return 'fa-chalkboard-teacher';
        }
    }

    // 🔹 Légende
    const legend = L.control({ position: 'bottomright' });
    legend.onAdd = function () {
        const div = L.DomUtil.create('div', 'info legend bg-white bg-opacity-75 rounded shadow p-3 small text-dark');
        div.innerHTML = `
            <div class="fw-semibold d-flex align-items-center mb-2">
                <i class="fas fa-layer-group text-primary me-2"></i> Légende
            </div>

            <div class="d-flex align-items-center mb-1">
                <span class="d-inline-flex justify-content-center align-items-center" style="width:20px; height:20px; background-color:blue; border-radius:50%; color:white; margin-right:6px;">
                    <i class="fa-solid fa-droplet" style="font-size:10px;"></i>
                </span> Eau Potable
            </div>

            <div class="d-flex align-items-center mb-1">
                <span class="d-inline-flex justify-content-center align-items-center" style="width:20px; height:20px; background-color:green; border-radius:50%; color:white; margin-right:6px;">
                    <i class="fa-solid fa-water" style="font-size:10px;"></i>
                </span> Assainissement
            </div>

            <div class="d-flex align-items-center mb-1">
                <span class="d-inline-flex justify-content-center align-items-center" style="width:20px; height:20px; background-color:red; border-radius:50%; color:white; margin-right:6px;">
                    <i class="fa-solid fa-plug" style="font-size:10px;"></i>
                </span> Électricité
            </div>

            <div class="d-flex align-items-center mb-1">
                <span class="d-inline-flex justify-content-center align-items-center" style="width:20px; height:20px; background-color:orange; border-radius:50%; color:white; margin-right:6px;">
                    <i class="fa-solid fa-lightbulb" style="font-size:10px;"></i>
                </span> Éclairage Public
            </div>

        `;
        return div;
    };
    legend.addTo(map);

    // 🔹 Ajout des marqueurs des projets
    if (typeof projets !== 'undefined' && Array.isArray(projets)) {
        projets.forEach(projet => {
            if (projet.Localisation) {
                const [lat, lng] = projet.Localisation.split(',').map(Number);
                if (!isNaN(lat) && !isNaN(lng)) {
                    const color = getColorByMetier(projet.Metier);
                    const iconClass = getIconClass(projet.Metier);

                    const marker = L.marker([lat, lng], {
                        icon: L.divIcon({
                            className: 'custom-marker',
                            html: `<div style="background-color: ${color}; color: white; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; box-shadow: 0 0 4px rgba(0,0,0,0.3);">
                                <i class="${iconClass}"></i>
                            </div>`,
                            iconSize: [32, 32]
                        })
                    }).addTo(map);

                    marker.bindPopup(`
                        <div class="small">
                            <strong>Nom :</strong> ${projet?.Nom || 'N/A'}<br>
                            <strong>Date de début :</strong> ${projet?.DateD ? new Date(projet.DateD).toLocaleDateString('fr-FR') : 'N/A'}<br>
                            <strong>Date de fin :</strong> ${projet?.DateF ? new Date(projet.DateF).toLocaleDateString('fr-FR') : 'N/A'}<br>
                            <strong>Budget :</strong> ${projet?.Budget != null ? new Intl.NumberFormat('fr-FR').format(projet.Budget) + ' Dhs' : 'N/A'}<br>
                            <strong>Responsable :</strong> ${projet?.Responsable || 'N/A'}<br>
                            <strong>Coordonnées :</strong> ${lat.toFixed(5)}, ${lng.toFixed(5)}
                        </div>
                    `);
                }
            }
        });
    }
});
</script>



    <style>
    .leaflet-control-attribution {
        font-size: 10px;
        opacity: 0.3;
    }
    </style>

    </div> <!-- Fin Content Row -->
    </div>     <!-- /.container-fluid -->
    </div>    <!-- End of Page Content -->

<?php include 'includes/footer.php'; ?>
<?php include 'includes/scripts.php'; ?>