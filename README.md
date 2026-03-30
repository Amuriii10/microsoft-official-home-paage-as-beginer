# microsoft-official-home-paage-as-beginer
Am bigneer  in futre big programer
bootstrap lover

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.4.1/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link rel="stylesheet" href="gemni.css">
    <title>Microsoft – Official Home Page</title>
    <style>
        /* Typography & Core */
        body {
            font-family: 'Segoe UI', SegoeUI, "Helvetica Neue", Helvetica, Arial, sans-serif;
            color: #1b1b1b;
            -webkit-font-smoothing: antialiased;
        }

        /* Modernized Navbar */
        .navbar {
            background: #fff !important;
            padding: 0 5%;
            height: 54px;
        }
        .navbar-brand img { width: 108px; }
        .nav-item .nav-link {
            color: #262626 !important;
            font-size: 13px;
            padding: 16px 10px !important;
            border-bottom: 2px solid transparent;
        }
        .nav-item .nav-link:hover { border-bottom: 2px solid #262626; }
        
        .nav-icon { font-size: 14px; margin-left: 5px; }

        /* Hero AI Section */
        .hero-banner {
            background: linear-gradient(135deg, #0a2540 0%, #1b365d 60%, #0067b8 100%);
            padding: 80px 0;
            margin-bottom: 48px;
            border-radius: 2px;
            color: #fff;
        }
        .hero-banner h1 { font-weight: 600; font-size: 36px; margin-bottom: 24px; }

        /* Buttons */
        .btn-ms {
            background-color: #0067b8;
            color: #fff !important;
            border-radius: 2px;
            font-weight: 600;
            padding: 10px 24px;
            border: none;
        }
        .btn-ms:hover { background-color: #005da6; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        
        .btn-ms-outline {
            background: #fff;
            color: #0067b8 !important;
            border: 1px solid #0067b8;
        }

        /* Card Component */
        .ms-card {
            border: none;
            border-radius: 0;
            background: transparent;
            margin-bottom: 2rem;
            transition: transform 0.2s ease;
        }
        .ms-card:hover { transform: translateY(-4px); }
        .ms-card img { width: 100%; border-radius: 0; }
        .ms-card-body { padding: 20px 0; }
        .ms-card-title { font-size: 22px; font-weight: 600; margin-bottom: 10px; }
        .ms-card-link {
            color: #0067b8;
            font-weight: 600;
            text-decoration: none;
            display: inline-block;
            margin-top: 10px;
        }
        .ms-card-link:after { content: ' >'; }
        .ms-card-link:hover { text-decoration: underline; }

        .container-wide { max-width: 1600px; margin: 0 auto; padding: 0 5%; }
        .section-title { font-weight: 600; font-size: 28px; margin: 40px 0 24px 0; }
        
        .ms-badge {
            background: #ffb900;
            color: #000;
            font-size: 12px;
            font-weight: 600;
            padding: 2px 12px;
            display: inline-block;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>

<nav class="navbar navbar-expand-lg navbar-light border-bottom sticky-top">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">
            <img src="https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE1Mu3b?ver=5c31" alt="MS Logo">
        </a>
        <div class="collapse navbar-collapse">
            <ul class="navbar-nav mr-auto">
                <li class="nav-item"><a class="nav-link" href="#">Microsoft 365</a></li>
                <li class="nav-item"><a class="nav-link" href="#">Teams</a></li>
                <li class="nav-item"><a class="nav-link" href="#">Copilot</a></li>
                <li class="nav-item"><a class="nav-link" href="#">Windows</a></li>
                <li class="nav-item"><a class="nav-link" href="#">Surface</a></li>
                 <li class="nav-item"><a class="nav-link" href="#">Deals</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Xbox</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Smallbusiness</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Support</a></li>
            </ul>
            <div class="navbar-nav ml-auto align-items-center">
               
                <!-- <li class="nav-item dropdown position-static">
    <a class="nav-link dropdown-toggle" href="#" id="allMS" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
        All Microsoft
    </a>
    <div class="dropdown-menu w-100 shadow-sm border-0 rounded-0 m-0 p-0" style="background: #f2f2f2;" aria-labelledby="allMS">
        <div class="container-wide py-4">
            <div class="ms-select-grid">
                <div class="grid-cell"><a href="#">Software</a></div>
                <div class="grid-cell"><a href="#">Windows</a></div>
                <div class="grid-cell"><a href="#">Office</a></div>
                <div class="grid-cell"><a href="#">Outlook</a></div>
                <div class="grid-cell"><a href="#">Teams</a></div>
                <div class="grid-cell"><a href="#">OneDrive</a></div>
                <div class="grid-cell"><a href="#">OneNote</a></div>
                <div class="grid-cell"><a href="#">Edge</a></div>
                <div class="grid-cell"><a href="#">Skype</a></div>
                <div class="grid-cell"><a href="#">Defender</a></div>
                
                <div class="grid-cell"><a href="#">Surface</a></div>
                <div class="grid-cell"><a href="#">Xbox</a></div>
                <div class="grid-cell"><a href="#">Accessories</a></div>
                <div class="grid-cell"><a href="#">HoloLens</a></div>
                <div class="grid-cell"><a href="#">Laptops</a></div>
                <div class="grid-cell"><a href="#">Tablets</a></div>
                <div class="grid-cell"><a href="#">Monitors</a></div>
                <div class="grid-cell"><a href="#">Gaming</a></div>
                <div class="grid-cell"><a href="#">VR/Mixed</a></div>
                <div class="grid-cell"><a href="#">PC Parts</a></div>

                <div class="grid-cell"><a href="#">Azure</a></div>
                <div class="grid-cell"><a href="#">Dynamics</a></div>
                <div class="grid-cell"><a href="#">SQL Server</a></div>
                <div class="grid-cell"><a href="#">Visual Studio</a></div>
                <div class="grid-cell"><a href="#">Power BI</a></div>
                <div class="grid-cell"><a href="#">Advertising</a></div>
                <div class="grid-cell"><a href="#">Education</a></div>
                <div class="grid-cell"><a href="#">Security</a></div>
                <div class="grid-cell"><a href="#">Dev Center</a></div>
                <div class="grid-cell"><a href="#">Support</a></div>
            </div>
            
            <div class="text-center mt-4 border-top pt-3">
                <a href="#" class="ms-card-link text-dark">View Sitemap</a>
            </div>
        </div>
    </div>
</li> -->
<li class="nav-item dropdown position-static">
    <a class="nav-link dropdown-toggle" href="#" id="allMS" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
        All Microsoft
    </a>
    <div class="dropdown-menu w-100 shadow-sm border-0 rounded-0 m-0 p-0  nav-margin" style="background: #f2f2f2;" aria-labelledby="allMS">
        <div class="container-wide py-4">
            <p class="small font-weight-bold mb-3 text-uppercase px-3">Explore All Products</p>
            
            <div class="row no-gutters ms-grid-5">
                <div class="col-ms-5"><a href="#">Windows</a></div>
                <div class="col-ms-5"><a href="#">Office</a></div>
                <div class="col-ms-5"><a href="#">Outlook</a></div>
                <div class="col-ms-5"><a href="#">Teams</a></div>
                <div class="col-ms-5"><a href="#">OneDrive</a></div>
                
                <div class="col-ms-5"><a href="#">OneNote</a></div>
                <div class="col-ms-5"><a href="#">Edge</a></div>
                <div class="col-ms-5"><a href="#">Skype</a></div>
                <div class="col-ms-5"><a href="#">Surface</a></div>
                <div class="col-ms-5"><a href="#">Xbox</a></div>
                
                <div class="col-ms-5"><a href="#">Accessories</a></div>
                <div class="col-ms-5"><a href="#">HoloLens</a></div>
                <div class="col-ms-5"><a href="#">Laptops</a></div>
                <div class="col-ms-5"><a href="#">Tablets</a></div>
                <div class="col-ms-5"><a href="#">Gaming</a></div>

                <div class="col-ms-5"><a href="#">Azure</a></div>
                <div class="col-ms-5"><a href="#">Dynamics 365</a></div>
                <div class="col-ms-5"><a href="#">SQL Server</a></div>
                <div class="col-ms-5"><a href="#">Visual Studio</a></div>
                <div class="col-ms-5"><a href="#">Power BI</a></div>

                <div class="col-ms-5"><a href="#">Power Apps</a></div>
                <div class="col-ms-5"><a href="#">Advertising</a></div>
                <div class="col-ms-5"><a href="#">Education</a></div>
                <div class="col-ms-5"><a href="#">Security</a></div>
                <div class="col-ms-5"><a href="#">Microsoft 365</a></div>

                <div class="col-ms-5"><a href="#">Small Business</a></div>
                <div class="col-ms-5"><a href="#">Support</a></div>
                <div class="col-ms-5"><a href="#">Gift Cards</a></div>
                <div class="col-ms-5"><a href="#">Dev Center</a></div>
                <div class="col-ms-5"><a href="#">Site Map</a></div>

                <div class="col-ms-5"><a href="#">Store Locations</a></div>
                <div class="col-ms-5"><a href="#">Privacy</a></div>
                <div class="col-ms-5"><a href="#">Terms of Use</a></div>
                <div class="col-ms-5"><a href="#">Trademarks</a></div>
                <div class="col-ms-5"><a href="#">About our Ads</a></div>
            </div>
            <div class="text-center mt-4 border-top pt-3">
                <a href="#" class="ms-card-link text-dark">View Sitemap</a>
            </div>
        </div>
    </div>
</li>
                <a class="nav-link" href="#">Search <i class="fa-solid fa-magnifying-glass nav-icon"></i></a>
                <a class="nav-link" href="#">Cart <i class="fa-solid fa-cart-shopping nav-icon"></i></a>
                <a class="nav-link" href="#">Sign In <i class="fa-regular fa-circle-user nav-icon"></i></a>
            </div>
        </div>
    </div>
</nav>

<div class="container-wide">
    <div class="hero-banner text-center mt-4">
        <h1>How can we help you today?</h1>
        <div class="px-3">
            <div class="input-group mb-4 mx-auto shadow-sm" style="max-width: 600px; background: #fff; border: 1px solid #858585;">
                <input type="text" class="form-control border-0 p-4" placeholder="Ask about products, support, or AI...">
                <div class="input-group-append">
                    <button class="btn btn-link text-dark text-decoration-none px-3" type="button"><i class="fa-solid fa-magnifying-glass"></i></button>
                </div>
            </div>
            <div class="amir d-flex flex-wrap justify-content-center">
                <a href="#" class="btn btnn btn-ms mx-2 mb-2 border border-white" style="border-radius:999px;">Shop Surface Laptop</a>
                <a href="#" class="btn btn-ms mx-2 mb-2 border border-white" style="border-radius:999px;">Setup Microsoft 365</a>
                <a href="#" class="btn btn-ms mx-2 mb-2 border border-white" style="border-radius:999px;">Setup Microsoft 365</a>
            </div>
        </div>
    </div>

    <div class="row">
        <div class="col-md-3 col-sm-6">
            <div class="card ms-card3px">
                <im0g src="https://placehold.co/600x337/f2f2f2/444444?text=Surface+Pro" alt="Surface">
                <div class="ms-card-body">
                    <span class="ms-badge">New</span>
                    <h5 class="ms-card-title">Surface Pro</h5>
                    <p class="card-text text-muted">A 2-in-1 that’s more powerful than ever. Perfect for creators.</p>
                    <a href="#" class="ms-card-link">Shop now</a>
                </div>
            </div>
        </div>
        <div class="col-md-3 col-sm-6">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/f2f2f2/444444?text=Xbox+Series+X" alt="Xbox">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Xbox Series X</h5>
                    <p class="card-text text-muted">The fastest, most powerful Xbox ever. Play thousands of titles.</p>
                    <a href="#" class="ms-card-link">See consoles</a>
                </div>
            </div>
        </div>
        <div class="col-md-3 col-sm-6">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/f2f2f2/444444?text=Copilot+AI" alt="AI">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Copilot for Web</h5>
                    <p class="card-text text-muted">Your everyday AI companion. Get answers and generate images.</p>
                    <a href="#" class="ms-card-link">Try for free</a>
                </div>
            </div>
        </div>
        <div class="col-md-3 col-sm-6">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/f2f2f2/444444?text=Windows+11" alt="Windows">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Windows 11</h5>
                    <p class="card-text text-muted">Designed for hybrid work. Powerful for employees. Secure for all.</p>
                    <a href="#" class="ms-card-link">Check compatibility</a>
                </div>
            </div>
        </div>
    </div>

    <h2 class="section-title">For Business</h2>
    <div class="row mb-5">
        <div class="col-md-3">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/0067b8/ffffff?text=Azure" alt="Azure">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Microsoft Azure</h5>
                    <p class="card-text text-muted">Build, manage applications across multiple clouds.</p>
                    <a href="#" class="ms-card-link">Explore Azure</a>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/e6e6e6/444444?text=Teams" alt="Teams">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Teams Phone</h5>
                    <p class="card-text text-muted">Stay connected from anywhere with cloud calling.</p>
                    <a href="#" class="ms-card-link">Learn more</a>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/000000/ffffff?text=365+Biz" alt="M365">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">M365 Business</h5>
                    <p class="card-text text-muted">Security and productivity apps in one solution.</p>
                    <a href="#" class="ms-card-link">See plans</a>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div class="card ms-card">
                <img src="https://placehold.co/600x337/f2f2f2/444444?text=Windows+365" alt="Win365">
                <div class="ms-card-body">
                    <h5 class="ms-card-title">Windows 365</h5>
                    <p class="card-text text-muted">Stream your Windows experience from the cloud.</p>
                    <a href="#" class="ms-card-link">Get it today</a>
                </div>
            </div>
        </div>
    </div>
</div>

<script src="https://code.jquery.com/jquery-3.4.1.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.4.1/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
<!-- css -->
.navbar .dropdown { position: static; }

/* Custom 5-column grid logic */
.ms-grid-5 {
    display: flex;
    flex-wrap: wrap;
}

.col-ms-5 {
    position: relative;
    width: 100%;
    /* 100% divided by 5 columns = 20% */
    flex: 0 0 20%;
    max-width: 20%;
    padding: 10px 15px;
}
 
.nav-margin{
    margin-left: 30px;
    margin-right: 60px;
}
/* Link styling */
.col-ms-5 a {
    color: #262626;
    font-size: 13px;
    text-decoration: none;
    display: block;
    padding: 8px 12px;
    border: 1px solid transparent;
}
.amir{
    border-radius: 2px;
    border-radius-color: white;
}
.col-ms-5 a:hover {
    background-color: #e6e6e6;
    color: #000;
}

.dropdown-menu {
    top: 54px !important;
}

@media (max-width: 992px) {
    .col-ms-5 {
        flex: 0 0 50%;
        max-width: 50%;
    }
}

