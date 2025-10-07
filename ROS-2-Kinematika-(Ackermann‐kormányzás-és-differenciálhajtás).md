# ROS 2 Kinematika (Ackermann-kormányzás és differenciálhajtás)

Ez a dokumentum két ROS 2 node működését írja le, amelyek szimulálják a robotok kinematikáját és `tf` transzformációkat publikálnak vizualizációhoz és további feldolgozáshoz:

- **Ackermann Steering TF Node**: autószerű geometria; az első kerekek kormányoznak, mindegyik kerék gördül.
- **Differenciál Drive TF Node**: két függetlenül hajtott kerék; kanyarodás a jobb- és baloldali kerekek szögsebességének különbségével valósul meg.

Mindkét node:
- Feliratkozik a `cmd_vel` (`geometry_msgs/Twist`) topikra a sebességparancsok fogadásához.
- Számolja és integrálja a síkbeli robotpozíciót `(x, y, yaw)` a `map` fix keretben.
- `tf` transzformációkat küld a robot bázisáról és kerekeiről, amelyeket RViz-ben lehet vizualizálni.

---

## Követelmények

- ROS 2 (rclpy)
- Könyvtárak: `geometry_msgs`, `tf2_ros`, `tf_transformations`
- Fix keret: `map`
- Bázis keret: `base_link`  
  (Az origó helyzete a robot típustól függ, lásd alább.)

---

## 1) Ackermann Steering TF Node

### Cél és működés

Egy egyszerű Ackermann járműmodell:
- A `cmd_vel.linear.x` a haladási sebességet adja $v$ [m/s].
- A `cmd_vel.angular.z` a **kormányzási szög** $\delta$ [rad] (korlátozva a megengedett tartomány szerint).
- A jármű pozícióját az alábbi egyenletekkel számolja:

$$
R = \frac{L}{\tan \delta}, \qquad \omega = \frac{v}{R}
$$

ahol $L$ a tengelytáv, $\omega$ a szögsebesség.

- Publikálja a `map → base_link` transzformációt és a kerekek pozícióját:
  - hátsó kerekek: csak gördülnek,
  - első kerekek: kormányoznak és gördülnek.

### Frame-ek és geometria

- `base_link`: a hátsó tengely közepénél van.
- Nyomtáv (`track`): bal kerék `+track/2`, jobb kerék `-track/2`.
- A kerekek a helyi y tengely körül forognak (gördülés), a kormányzás az alváz z tengelye körül történik.

### Paraméterek

- `wheelbase` $L$: tengelytáv (alapértelmezett: 0.3 m)
- `track`: nyomtáv (alapértelmezett: 0.2 m)
- `wheel_radius` $r$: keréksugár (alapértelmezett: 0.05 m)
- `dt`: időlépés (alapértelmezett: 0.05 s)
- `max_steer`: maximális kormányzási szög (alapértelmezett: ±35°)

### Topikok

- `cmd_vel` (Twist):
  - `linear.x` → sebesség $v$
  - `angular.z` → kormányzási szög $\delta$

### Publikált TF-ek

- `map → base_link`
- `base_link → rear_left_wheel`, `rear_right_wheel`
- `base_link → front_left_wheel`, `front_right_wheel`

### Kinematika

- Euler integráció:

$$
x \leftarrow x + v \cos(\psi)\, dt
$$

$$
y \leftarrow y + v \sin(\psi)\, dt
$$

$$
\psi \leftarrow \psi + \omega\, dt
$$

- Első kerekek pályasugara:

$$
R_\text{bal} = \sqrt{\bigl(R - \tfrac{\text{track}}{2}\bigr)^2 + L^2}
$$

$$
R_\text{jobb} = \sqrt{\bigl(R + \tfrac{\text{track}}{2}\bigr)^2 + L^2}
$$

### Megjegyzések

- Feltételezi: nincs megcsúszás, sík terep.
- Fontos: itt `angular.z` a kormányzási szög, nem a szögsebesség!

---

## 2) Differenciál Drive TF Node

### Cél és működés

Egy egyszerű differenciálhajtású robotmodell:
- `cmd_vel.linear.x` → előremeneti sebesség $v$ [m/s].
- `cmd_vel.angular.z` → szögsebesség $\omega$ [rad/s].
- Kerekek sebessége:

$$
v_l = v - \tfrac{b}{2}\,\omega, \qquad v_r = v + \tfrac{b}{2}\,\omega
$$

- Euler integrációval számolja a pozíciót, és publikálja a `tf`-eket:
  - `map → base_link`,
  - `base_link → left_wheel`, `right_wheel`.

### Keretek és geometria

- `base_link`: a két hajtott kerék középpontjában van.
- Bal kerék: `+b/2` y irányban.
- Jobb kerék: `-b/2` y irányban.
- Kerekek a saját y tengelyük körül forognak.

### Paraméterek

- `wheel_radius` $r$: keréksugár (alapértelmezett: 0.05 m)
- `track` $b$: tengelyszélesség (alapértelmezett: 0.3 m)
- `dt`: időlépés (alapértelmezett: 0.05 s)

### Topikok

- `cmd_vel`:
  - `linear.x` → $v$
  - `angular.z` → $\omega$

### Publikált TF-ek

- `map → base_link`
- `base_link → left_wheel`, `right_wheel`

### Megjegyzések

- Feltételezi: nincs megcsúszás, sík terep.
- `angular.z` jelentése: itt **valóban a szögsebesség**.

---

## Megoldások (képletek javítva)

### 3. feladat – Differenciál hajtás

A kerék peremének lineáris sebessége és a szögsebessége között a kapcsolat:  

$$
v = \omega \cdot r \quad \Rightarrow \quad \omega = \frac{v}{r}
$$

Az integráció:  

$$
\theta \leftarrow \theta + \omega \cdot dt
$$

---

### 4. feladat – Ackermann hajtás

Kanyarban a belső és külső első kerék különböző sugarú pályán mozog.  
A szögsebesség számítása:  

$$
\omega_\text{kerék} = \frac{v_\text{kerék}}{r}
$$

Integráció:  

$$
\theta \leftarrow \theta + \omega_\text{kerék} \cdot dt
$$

---

### 5. feladat – TF transzformáció

A bal kerék helyzete:  

$$
x = 0, \quad y = +\tfrac{\text{track}}{2}
$$

A jobb kerék esetén:  

$$
y = -\tfrac{\text{track}}{2}
$$

A kerék forgása a helyi y tengely körül történik:  

`q = quaternion_from_euler(0, θ, 0)`


