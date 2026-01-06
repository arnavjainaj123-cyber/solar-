<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>3D Solar System</title>
<style>
  body { margin: 0; overflow: hidden; background: black; color: white; font-family: Arial; }
  #info {
    position: absolute;
    top: 20px;
    right: 20px;
    width: 250px;
    padding: 12px;
    background: rgba(0,0,0,0.8);
    border: 1px solid white;
    display: none;
  }
</style>
</head>
<body>

<div id="info"></div>

<script src="https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.158.0/examples/js/controls/OrbitControls.js"></script>

<script>
const scene = new THREE.Scene();

// Camera
const camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 2000);
camera.position.set(0, 40, 90);

// Renderer
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Controls
const controls = new THREE.OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

// Lights
scene.add(new THREE.AmbientLight(0xffffff, 0.4));
const sunLight = new THREE.PointLight(0xffffff, 2);
scene.add(sunLight);

// Sun
const sun = new THREE.Mesh(
  new THREE.SphereGeometry(6, 32, 32),
  new THREE.MeshBasicMaterial({ color: 0xffaa00 })
);
scene.add(sun);

// Planet data
const planetData = [
  { name:"Mercury", size:0.8, dist:10, speed:0.04, color:0xaaaaaa, info:"Closest planet" },
  { name:"Venus", size:1.2, dist:14, speed:0.03, color:0xffcc88, info:"Hottest planet" },
  { name:"Earth", size:1.3, dist:18, speed:0.02, color:0x2266ff, info:"Our home" },
  { name:"Mars", size:1, dist:22, speed:0.018, color:0xff5533, info:"Red planet" },
  { name:"Jupiter", size:3, dist:30, speed:0.01, color:0xffaa77, info:"Largest planet" },
  { name:"Saturn", size:2.5, dist:38, speed:0.009, color:0xffddaa, ring:true, info:"Has rings" },
  { name:"Uranus", size:2, dist:46, speed:0.007, color:0x66ffff, info:"Ice giant" },
  { name:"Neptune", size:2, dist:54, speed:0.006, color:0x3333ff, info:"Farthest planet" }
];

const planets = [];

// Create planets
planetData.forEach(p => {
  const planet = new THREE.Mesh(
    new THREE.SphereGeometry(p.size, 32, 32),
    new THREE.MeshStandardMaterial({ color: p.color })
  );

  planet.angle = Math.random() * Math.PI * 2;
  planet.userData = p;
  scene.add(planet);

  // Saturn ring
  if (p.ring) {
    const ring = new THREE.Mesh(
      new THREE.RingGeometry(p.size + 1, p.size + 3, 64),
      new THREE.MeshBasicMaterial({ color: 0xcccccc, side: THREE.DoubleSide })
    );
    ring.rotation.x = Math.PI / 2;
    planet.add(ring);
  }

  planets.push(planet);
});

// Click detection
const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();
const infoBox = document.getElementById("info");

window.addEventListener("click", e => {
  mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
  mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;

  raycaster.setFromCamera(mouse, camera);
  const hits = raycaster.intersectObjects(planets);

  if (hits.length) {
    const p = hits[0].object;
    infoBox.style.display = "block";
    infoBox.innerHTML = `<h3>${p.userData.name}</h3><p>${p.userData.info}</p>`;
    controls.target.copy(p.position);
  }
});

// Animation loop
function animate() {
  requestAnimationFrame(animate);

  planets.forEach(p => {
    p.angle += p.userData.speed;
    p.position.x = Math.cos(p.angle) * p.userData.dist;
    p.position.z = Math.sin(p.angle) * p.userData.dist;
    p.rotation.y += 0.01;
  });

  controls.update();
  renderer.render(scene, camera);
}

animate();

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
</script>

</body>
</html>
