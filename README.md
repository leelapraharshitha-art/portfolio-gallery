# portfolio-gallery
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Portfolio Gallery</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f4f4f4;
      color: #333;
    }
    h1 {
      text-align: center;
      margin-top: 30px;
      font-size: 2.2em;
      color: #222;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 40px;
      max-width: 1200px;
      margin: auto;
    }
    .gallery-item {
      background: white;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
      overflow: hidden;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .gallery-item:hover {
      transform: translateY(-5px);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
    }
    .gallery-item img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      display: block;
    }
    .caption {
      padding: 15px;
      text-align: center;
      font-size: 1.1em;
      font-weight: bold;
      background-color: #fff;
    }
    @media (max-width: 600px) {
      h1 {
        font-size: 1.6em;
      }
      .caption {
        font-size: 1em;
      }
    }
  </style>
</head>
<body>
  <h1>My Portfolio Gallery</h1>
  <div class="gallery">
    <div class="gallery-item">
      <img src="https://static.vecteezy.com/system/resources/thumbnails/049/855/347/small_2x/nature-background-high-resolution-wallpaper-for-a-serene-and-stunning-view-photo.jpg" alt="Project 1" />
      <div class="caption">Project 1</div>
    </div>

    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1535463731090-e34f4b5098c5" alt="Project 2" />
      <div class="caption">Project 2</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.picxy.com/cache/2021/5/13/d1e500286c501f3064af38f36fc90909.jpg" alt="Project 3" />
      <div class="caption">Project 3</div>
    </div>
    <div class="gallery-item">
      <img src="https://static.vecteezy.com/system/resources/thumbnails/049/855/272/small_2x/nature-background-high-resolution-wallpaper-for-a-serene-and-stunning-view-photo.jpg" alt="Project 4" />
      <div class="caption">Project 4</div>
    </div>
    <div class="gallery-item">
      <img src="https://www.hdwallpapers.in/download/rays_landscape_white_flowers_pond_sunrise_grass_reflection_mountains_wallpaper_sky_background_hd_nature-2560x1440.jpg" alt="Project 5" />
      <div class="caption">Project 5</div>
    </div>
    <div class="gallery-item">
      <img src="https://wallup.net/wp-content/uploads/2016/01/207969-landscape-nature-748x421.jpg" alt="Project 6" />
      <div class="caption">Project 6</div>
    </div>
  </div>
</body>
</html>
