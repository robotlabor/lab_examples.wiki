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
- A `cmd_vel.linear.x` a haladási sebességet adja \( v \) [m/s].
- A `cmd_vel.angular.z` a **kormányzási szög** \( \delta \) [rad] (korlátozva a megengedett tartomány szerint).
- A jármű pozícióját az alábbi egyenletekkel számolja:
  R = \frac{L}{\tan\delta}, \qquad \omega = \frac{v}{R},
  \]
  ahol \(L\) a tengelytáv, \(\omega\) a szögsebesség.
- Publikálja a `map → base_link` transzformációt és a kerekek pozícióját:
  - hátsó kerekek: csak gördülnek,
  - első kerekek: kormányoznak és gördülnek.

### Frame-ek és geometria

- `base_link`: a hátsó tengely közepénél van.
- Nyomtáv (`track`): bal kerék `+track/2`, jobb kerék `-track/2`.
- A kerekek a helyi y tengely körül forognak (gördülés), a kormányzás az alváz z tengelye körül történik.

### Paraméterek

- `wheelbase` \(L\): tengelytáv (alapértelmezett: 0.3 m)
- `track`: nyomtáv (alapértelmezett: 0.2 m)
- `wheel_radius` \(r\): keréksugár (alapértelmezett: 0.05 m)
- `dt`: időlépés (alapértelmezett: 0.05 s)
- `max_steer`: maximális kormányzási szög (alapértelmezett: ±35°)

### Topikok

- `cmd_vel` (Twist):
  - `linear.x` → sebesség \(v\)
  - `angular.z` → kormányzási szög \(\delta\)

### Publikált TF-ek

- `map → base_link`
- `base_link → rear_left_wheel`, `rear_right_wheel`
- `base_link → front_left_wheel`, `front_right_wheel`

### Kinematika

- Euler integráció:
  \[
  x \leftarrow x + v\cos(\psi)\,dt,\quad
  y \leftarrow y + v\sin(\psi)\,dt,\quad
  \psi \leftarrow \psi + \omega\,dt.
  \]
- Első kerekek pályasugara:
  \[
  R_\text{bal} = \sqrt{\bigl(R - \tfrac{\text{track}}{2}\bigr)^2 + L^2},\quad
  R_\text{jobb} = \sqrt{\bigl(R + \tfrac{\text{track}}{2}\bigr)^2 + L^2}.
  \]

### Megjegyzések

- Feltételezi: nincs megcsúszás, sík terep.
- Fontos: itt `angular.z` a kormányzási szög, nem a szögsebesség!

---

## 2) Differenciál Drive TF Node

### Cél és működés

Egy egyszerű differenciálhajtású robotmodell:
- `cmd_vel.linear.x` → előremeneti sebesség \( v \) [m/s].
- `cmd_vel.angular.z` → szögsebesség \( \omega \) [rad/s].
- Kerekek sebessége:
  \[
  v_l = v - \tfrac{b}{2}\omega,\quad v_r = v + \tfrac{b}{2}\omega
  \]
- Euler integrációval számolja a pozíciót, és publikálja a `tf`-eket:
  - `map → base_link`,
  - `base_link → left_wheel`, `right_wheel`.

### Keretek és geometria

- `base_link`: a két hajtott kerék középpontjában van.
- Bal kerék: `+b/2` y irányban.
- Jobb kerék: `-b/2` y irányban.
- Kerekek a saját y tengelyük körül forognak.

### Paraméterek

- `wheel_radius` \(r\): keréksugár (alapértelmezett: 0.05 m)
- `track` \(b\): tengelyszélesség (alapértelmezett: 0.3 m)
- `dt`: időlépés (alapértelmezett: 0.05 s)

### Topikok

- `cmd_vel`:
  - `linear.x` → \(v\)
  - `angular.z` → \(\omega\)

### Publikált TF-ek

- `map → base_link`
- `base_link → left_wheel`, `right_wheel`

### Megjegyzések

- Feltételezi: nincs megcsúszás, sík terep.
- `angular.z` jelentése: itt **valóban a szögsebesség**.

---

## Használat és vizualizáció

### Indítás

```bash
ros2 run <package_name> ackermann_tf
ros2 run <package_name> diffdrive_tf
```

### Tesztparancsok

```bash
# Ackermann (angular.z = kormányzási szög)
ros2 topic pub -r 10 /cmd_vel geometry_msgs/Twist "{linear: {x: 0.5}, angular: {z: 0.3}}"

# Differenciál (angular.z = szögsebesség)
ros2 topic pub -r 10 /cmd_vel geometry_msgs/Twist "{linear: {x: 0.4}, angular: {z: 0.6}}"
```

### RViz

1. Fixed Frame: `map`.
2. TF display hozzáadása.
3. Opcionálisan tengelyek és URDF modell megjelenítése.

---

## Paraméterek felülírása

```bash
# Példa: Ackermann nagyobb tengelytávval
ros2 run <package_name> ackermann_tf --ros-args -p wheelbase:=0.45 -p track:=0.25
```

YAML fájlból:

```yaml
ackermann_tf:
  ros__parameters:
    wheelbase: 0.45
    track: 0.25
    wheel_radius: 0.05
    dt: 0.05
    max_steer: 0.5235987756

diffdrive_tf:
  ros__parameters:
    track: 0.3
    wheel_radius: 0.05
    dt: 0.05
```

---

# Hallgatói feladatok

### 1. Paraméterek hatásának vizsgálata
- Futtassa a node-okat különböző `wheelbase`, `track`, `wheel_radius` értékekkel.
- Írja le, hogyan változik a mozgás.

### 2. Egyenes és íves mozgás tesztelése
- Publikáljon `cmd_vel` parancsokat egyenes haladáshoz és kanyarodáshoz.
- Hasonlítsa össze Ackermann és differenciál hajtás esetén a kerékmozgásokat.

### 3. Differenciálhajtás – kód kiegészítése
Adott kódrészlet:

```python
v_l = self.v - (self.track/2.0)*self.omega
v_r = self.v + (self.track/2.0)*self.omega

# TODO: számítsa ki a kerék szögsebességeket
w_l = ...
w_r = ...

self.theta_l += ...
self.theta_r += ...
```

**Feladat:** egészítse ki a hiányzó sorokat.

### 4. Ackermann hajtás – kód kiegészítése
Adott kódrészlet:

```python
if abs(self.delta) > 1e-3:
    R = 
    omega = 
    R_left = math.sqrt((R - self.track/2)**2 + self.L**2)
    R_right = math.sqrt((R + self.track/2)**2 + self.L**2)
    v_left  = abs(omega) * R_left * math.copysign(1.0, self.v)
    v_right = abs(omega) * R_right * math.copysign(1.0, self.v)
else:
    v_left = v_right = self.v

# TODO: számítsa ki a szögsebességeket
w_left = ...
w_right = ...

self.theta_fl += ...
self.theta_fr += ...
```

### 5. TF transzformáció kiegészítése
Adott kódrészlet:

```python
tw = TransformStamped()
tw.header.frame_id = 'base_link'
tw.child_frame_id = 'left_wheel'

# TODO: pozíció és forgatás
tw.transform.translation.x = ...
tw.transform.translation.y = ...
qroll = tf_transformations.quaternion_from_euler(0, ..., 0)
tw.transform.rotation.x, tw.transform.rotation.y, tw.transform.rotation.z, tw.transform.rotation.w = qroll
```

**Feladat:** töltse ki a fordítást és a forgatást a bal kerékhez.


## Megoldások

### 3. feladat – Differenciál hajtás: kerék szögsebessége

**Kitöltendő rész helyes megoldása:**
```python
v_l = self.v - (self.track/2.0)*self.omega
v_r = self.v + (self.track/2.0)*self.omega

w_l = v_l / self.r
w_r = v_r / self.r

self.theta_l += w_l * self.dt
self.theta_r += w_r * self.dt
```

**Rövid indoklás:**  
A kerék peremének lineáris sebessége \( v = \omega r \), ezért \( \omega = v/r \).  
A szögelfordulásokat Euler-lépéssel integráljuk:  
\[
\theta \leftarrow \theta + \omega \cdot dt
\]

---

### 4. feladat – Ackermann hajtás: első kerekek szögsebessége

**Kitöltendő rész helyes megoldása:**
```python

if abs(self.delta) > 1e-3:
    R = self.L / math.tan(self.delta)
    omega = self.v / R
    R_left = math.sqrt((R - self.track/2)**2 + self.L**2)
    R_right = math.sqrt((R + self.track/2)**2 + self.L**2)
    v_left  = abs(omega) * R_left * math.copysign(1.0, self.v)
    v_right = abs(omega) * R_right * math.copysign(1.0, self.v)
else:
    v_left = v_right = self.v

w_left  = v_left  / self.r
w_right = v_right / self.r

self.theta_fl += w_left  * self.dt
self.theta_fr += w_right * self.dt
```

**Rövid indoklás:**  
Kanyarban a belső és külső első kerék más-más pályasugáron halad, ezért a peremi lineáris sebességük eltér.  
A szögsebesség mindkét esetben \( \omega = v/r \), majd Euler-integrációval frissítjük a szögeket.

---

### 5. feladat – TF transzformáció kiegészítése (bal kerék példa, differenciál)

**Kitöltendő rész helyes megoldása:**
```python
tw.transform.translation.x = 0.0
tw.transform.translation.y = self.track / 2.0

qroll = tf_transformations.quaternion_from_euler(0, self.theta_l, 0)
tw.transform.rotation.x, tw.transform.rotation.y, tw.transform.rotation.z, tw.transform.rotation.w = qroll
```

**Megjegyzés:**  
- A bal kerék laterális eltolása \( +\tfrac{\text{track}}{2} \), a jobb keréké \( -\tfrac{\text{track}}{2} \).  
- A gördülés a helyi \(y\) tengely körüli forgatásnak felel meg, ezért `quaternion_from_euler(0, theta, 0)`.  
