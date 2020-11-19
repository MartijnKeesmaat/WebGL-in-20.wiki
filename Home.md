# #s3e22 ALL YOUR HTML, Distorting fullscreen image - YouTube

Property: https://www.youtube.com/watch?v=5zuyptdjnmA&list=PLswdBLT9llbheHhZdGNw9RehJP1kvpMHY&index=23

So we started out with a simple plane with shader material.

# Set ratio of plane to the viewport

```glsl
if (this.width / this.height > 1) {
  this.plane.scale.x = this.camera.aspect;
} else {
  this.plane.scale.y = 1 / this.camera.aspect;
}
```

# Fill screen with plane

```glsl
const dist = this.camera.position.z;
const height = 1;
this.camera.fov = 2 * (180 / Math.PI) * Math.atan(height / (2 * dist));
```

# Add image to shader

Import image

```glsl
import img from '/img/img.jpg';
```

Convert image to texture and pass to the uniforms

```glsl
texture1: { type: 't', value: new THREE.TextureLoader().load(img) },
```

```glsl
uniform sampler2D texture1;

void main() {
  vec4 color = texture2D(texture1, vUv);
  gl_FragColor = color;
}
```

Yooo, things are getting interesting.

So we have this shader material.

Which has the uniforms, things we pass to the shaders.

When we want to animate something we update these!

So we have this progress for the animation which update, starting from zero.

```glsl
this.material = new THREE.ShaderMaterial({
      extensions: {
        derivatives: '#extension GL_OES_standard_derivatives: enable',
      },
      side: THREE.DoubleSide,
      uniforms: {
        time: { type: 'f', value: 0 },
        progress: { type: 'f', value: 0 },
        texture1: { type: 't', value: new THREE.TextureLoader().load(img) },
        resolution: { type: 'v4', value: new THREE.Vector4() },
        uvRate1: {
          value: new THREE.Vector2(1, 1),
        },
      },
      // wireframe: true,
      vertexShader: vertex,
      fragmentShader: fragment,
    });
```

In the vertex shader, we multiply the distortion by this progress.

```glsl
uniform float time;
uniform float progress;
varying vec2 vUv;
varying vec4 vPosition;
uniform vec2 pixels;

void main() {
  vec3 pos = position;

  float distance = length(uv - vec2(0.5));
  float maxdist = length(vec2(0.5));

  float normalizedDistance = distance / maxdist;

  float stickTo = normalizedDistance;

  pos.z += stickTo * progress;

  vUv = uv;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
}
```

This looks like one of those infinite zoom effects. Fuck man. Just fooling around and then this happens. This is magic. It feels similar to when I worked with Leo on the sphere with shaders.

[#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/e9e361df444fecb1b79a6c428a640ee9.mp4](#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/e9e361df444fecb1b79a6c428a640ee9.mp4)

[#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/f607d71e931e82381a63feab3c0edbdc.mp4](#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/f607d71e931e82381a63feab3c0edbdc.mp4)

Here's what's actually happening. We distort the points based on their position from the center.

[#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/d6dd0fda8881749b39f0e59bf7d245ab.mp4](#s3e22%20ALL%20YOUR%20HTML,%20Distorting%20fullscreen%20image%20%20288479ca1c874eebac6e2b4e1e9b1f1a/d6dd0fda8881749b39f0e59bf7d245ab.mp4)

# Pick up from here
[#s3e22 ALL YOUR HTML, Distorting fullscreen image](https://youtu.be/5zuyptdjnmA?t=2225)