## Introduction
Sommige technieken hebben impact op de performance (wordt nu ff niet op gelet)

## Tone mapping:

Convert High Dynamic Range (HDR) naar Low Dynamic Range (LDR)

Je hebt verschillende tonemappig:
- THREE.NoToneMapping (default)
- THREE.LinearToneMapping
- THREE.ReinhardToneMapping
- THREE.CineonToneMapping
- THREE.ACESFilmicToneMapping

Update toneMapping op de WebGLRenderer

// Tone mapping
renderer.toneMapping = THREE.ACESFilmicToneMapping

> Hoe je een ACESFilmicToneMapping toevoegd

gui.add(renderer, 'toneMapping', {
    No: THREE.NoToneMapping,
    Linear: THREE.LinearToneMapping,
    Reinhard: THREE.ReinhardToneMapping,
    Cineon: THREE.CineonToneMapping,
    ACESFilmic: THREE.ACESFilmicToneMapping,
})
> De GUI switching bij alle tonemapping

renderer.toneMappingExposure = 10
> Exposure: hoeveel licht je toelaat in de scene

gui.add(renderer, 'toneMappingExposure').min(0).max(10).step(0.001)
> Exposure GUI

## Antialiasing
aliasing is die pixel/stair like effect dat meestal te zien is op de randen vaan geometries

Als je minder pixels hebt op je computer screen dan kan je het niet goed zien. Dus het depends op je pixel ratio

Je kan super sampling (SSAA) of fullscreen sampling (FSAA) gebruiken.
Geeft een beetje het zelfde idee als een retina scherm dat het canvas dubbel zo groot is en dan verkleind.

Dit is makkelijk, maar echt slecht voor performance.

Multi sampling (MSAA)
als het de rand is mixed die met de nieghbour colors. het checked neighbour pixels.

const renderer = new THREE.WebGLRenderer({
    canvas: canvas,
    antialias: true
})
> Zo zet je de antialias aan

## Shadows
/**
 * Directional light
 */
const directionalLight = new THREE.DirectionalLight('#ffffff', 6)
directionalLight.position.set(3, 7, 6)
scene.add(directionalLight)

gui.add(directionalLight, 'intensity').min(0).max(10).step(0.001).name('LightIntensity')
gui.add(directionalLight.position, 'x').min(- 10).max(10).step(0.001).name('LightX')
gui.add(directionalLight.position, 'y').min(- 10).max(10).step(0.001).name('LightY')
gui.add(directionalLight.position, 'z').min(- 10).max(10).step(0.001).name('LightZ')

> Voegt directionalLight toe met gui

// Sadows
directionalLight.castShadow = true
gui.add(directionalLight, 'castShadow')
> de directional light moet castShaadow true hebben om shadow te casten

// Shadows
renderer.shadowMap.enabled = true
renderer.shadowMap.type = THREE.PCFSoftShadowMap
> De shadows moeten wel nog enabeld worden bij de renderer om te werken

// Helper
const directionalLightHelper = new THREE.CameraHelper(directionalLight.shadow.camera)
scene.add(directionalLightHelper)
> De helper is handig om te zien hoe de directionalLight eruit zien

// Target
directionalLight.target.position.set(0, 4, 0)
> De shadows werken nog niet, omdat het nog niet in het target (midden?) zit van het model. Dit kan je zien met de directionalLightHelper

het target werkt nog niet, omdat three.js matrices gebruikt.
Three.js changes de position, rotation en scla naar een matrix.

De target is niet in de scene, dus de matrix veranderd dan niet.

twee opties:
- Je kan de target in de scene zetten
- Je moet de matrix updated met de hand

// Target
directionalLight.target.position.set(0, 4, 0)
directionalLight.target.updateWorldMatrix()
> De matrix is hierbij geupdate

directionalLight.shadow.camera.far = 15
> Zodat de directional light camera niet te groot is, voor performance

directionalLight.shadow.mapSize.set(1024, 1024)
> Increase mapshadow voor een meer preciesere shadow (default is 512)

Shadow op de meshes toevoegen:
/**
 * Update all materials
 */
const updateAllMaterials = () =>
{
    scene.traverse((child) =>
    {
        if(child.isMesh)
        {
            child.castShadow = true
            child.receiveShadow = true
        }
    })
}

## Textures and color space
normal (GL) -> png (want data)

const textureLoader = new THREE.TextureLoader()
> add textureloader

/**
 * Floor
 */
const floorColorTexture = textureLoader.load('/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_diff_1k.jpg')
const floorNormalTexture = textureLoader.load('/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_nor_gl_1k.png')
const floorAORoughnessMetalnessTexture = textureLoader.load('/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_arm_1k.jpg')

const floor = new THREE.Mesh(
    new THREE.PlaneGeometry(8, 8),
    new THREE.MeshStandardMaterial({
        map: floorColorTexture,
        normalMap: floorNormalTexture,
        aoMap: floorAORoughnessMetalnessTexture,
        roughnessMap: floorAORoughnessMetalnessTexture,
        metalnessMap: floorAORoughnessMetalnessTexture
    })
)
> Add textures van floor

floor.rotation.x = - Math.PI * 0.5
scene.add(floor)
> roteer floor en add in scene

/**
 * Wall
 */
const wallColorTexture = textureLoader.load('/textures/castle_brick_broken_06/castle_brick_broken_06_diff_1k.jpg')
const wallNormalTexture = textureLoader.load('/textures/castle_brick_broken_06/castle_brick_broken_06_nor_gl_1k.png')
const wallAORoughnessMetalnessTexture = textureLoader.load('/textures/castle_brick_broken_06/castle_brick_broken_06_arm_1k.jpg')

const wall = new THREE.Mesh(
    new THREE.PlaneGeometry(8, 8),
    new THREE.MeshStandardMaterial({
        map: wallColorTexture,
        normalMap: wallNormalTexture,
        aoMap: wallAORoughnessMetalnessTexture,
        roughnessMap: wallAORoughnessMetalnessTexture,
        metalnessMap: wallAORoughnessMetalnessTexture
    })
)
> Add textures van muur

wall.position.y = 4
wall.position.z = -4
scene.add(wall)
> edit positie en voeg toe aan scene

De textures zien er erg washed out uit.
Komt omdat three.js alle textures bij default linear is, maar de color texture moet sRGB zijn

floorColorTexture.colorSpace = THREE.SRGBColorSpace
> color space bij de floor

Bij de model hoef je dit niet te doen, omdat het al in de gltf file zit.

## Hamburger
// Alien
gltfLoader.load(
    '/models/alien.glb',
    (gltf) =>
    {
        gltf.scene.scale.set(1.5, 1.5, 1.5)
        gltf.scene.position.set(0, 1, 0)
        scene.add(gltf.scene)

        updateAllMaterials()
    }
)
> Eigen model toevoegen

Je kijgt rare strepen op de model.
Dit noem je shadow acne

Je hebt hiervoor bis en normal bias nodig.
Bias = meer voor flat surfaces
normalBias = meer voor rounded surfaces

gui.add(directionalLight.shadow, 'normalBias').min(- 0.05).max(0.05).step(0.001)
gui.add(directionalLight.shadow, 'bias').min(- 0.05).max(0.5).step(0.001)
> Met de gui kan je kijken welke nummers de beste zijn hiervoor

directionalLight.shadow.normalBias = 0.04
directionalLight.shadow.bias = -0.004
> Zo gebruik je normalBias en Bias

--

Go further:

Je kan meerdere dingen toevoegen zoals:
- Ambient occlusion
- Depth of field
- Motion blur
- Bloom
- Fog
- Vignette
- Bokeh
- Etc.
^^ Veel van deze heeft post-processing nodig