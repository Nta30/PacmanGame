# BÃO CÃO Äá»’ ÃN MÃ”N Há»ŒC
# Äá»€ TÃ€I: XÃ‚Y Dá»°NG GAME PACMAN 2D Báº°NG NGÃ”N NGá»® JAVA

---

## Má»¤C Lá»¤C

- ChÆ°Æ¡ng 1: Má»ž Äáº¦U
- ChÆ°Æ¡ng 2: Tá»”NG QUAN Vá»€ Äá»€ TÃ€I
- ChÆ°Æ¡ng 3: CÆ  Sá»ž LÃ THUYáº¾T VÃ€ CÃ”NG NGHá»† Sá»¬ Dá»¤NG
- ChÆ°Æ¡ng 4: PHÃ‚N TÃCH VÃ€ THIáº¾T Káº¾ Há»† THá»NG
- ChÆ°Æ¡ng 5: TRIá»‚N KHAI VÃ€ CÃ€I Äáº¶T
- ChÆ°Æ¡ng 6: KIá»‚M THá»¬ VÃ€ ÄÃNH GIÃ
- ChÆ°Æ¡ng 7: Káº¾T LUáº¬N VÃ€ HÆ¯á»šNG PHÃT TRIá»‚N
- TÃ€I LIá»†U THAM KHáº¢O

---

## CHÆ¯Æ NG 1: Má»ž Äáº¦U

### 1.1. LÃ½ do chá»n Ä‘á» tÃ i

NgÃ nh cÃ´ng nghiá»‡p game Ä‘Ã£ vÃ  Ä‘ang phÃ¡t triá»ƒn máº¡nh máº½ trÃªn toÃ n tháº¿ giá»›i, trá»Ÿ thÃ nh má»™t trong nhá»¯ng lÄ©nh vá»±c giáº£i trÃ­ cÃ³ doanh thu cao nháº¥t. Trong Ä‘Ã³, dÃ²ng game 2D cá»• Ä‘iá»ƒn luÃ´n giá»¯ má»™t vá»‹ trÃ­ Ä‘áº·c biá»‡t trong lÃ²ng ngÆ°á»i chÆ¡i nhá» gameplay Ä‘Æ¡n giáº£n nhÆ°ng cuá»‘n hÃºt. Pacman â€” má»™t trong nhá»¯ng tá»±a game kinh Ä‘iá»ƒn nháº¥t má»i thá»i Ä‘áº¡i, Ä‘Æ°á»£c Namco phÃ¡t hÃ nh láº§n Ä‘áº§u vÃ o nÄƒm 1980 â€” Ä‘áº¿n nay váº«n Ä‘Æ°á»£c hÃ ng triá»‡u ngÆ°á»i chÆ¡i yÃªu thÃ­ch.

Viá»‡c phÃ¡t triá»ƒn láº¡i game Pacman báº±ng ngÃ´n ngá»¯ Java khÃ´ng chá»‰ lÃ  cÆ¡ há»™i Ä‘á»ƒ tÃ¬m hiá»ƒu sÃ¢u vá» láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng (OOP) mÃ  cÃ²n giÃºp sinh viÃªn tiáº¿p cáº­n vá»›i cÃ¡c khÃ¡i niá»‡m quan trá»ng trong phÃ¡t triá»ƒn game nhÆ°: vÃ²ng láº·p game (game loop), xá»­ lÃ½ va cháº¡m (collision detection), trÃ­ tuá»‡ nhÃ¢n táº¡o cho NPC (ghost AI), quáº£n lÃ½ tráº¡ng thÃ¡i game (state management), vÃ  láº­p trÃ¬nh Ä‘á»“ há»a 2D.

NgoÃ i ra, Ä‘á» tÃ i cÃ²n má»Ÿ rá»™ng thÃªm tÃ­nh nÄƒng chÆ¡i 2 ngÆ°á»i (2-player mode) â€” cho phÃ©p má»™t ngÆ°á»i chÆ¡i Ä‘iá»u khiá»ƒn Pacman vÃ  ngÆ°á»i cÃ²n láº¡i Ä‘iá»u khiá»ƒn Ghost â€” táº¡o nÃªn tráº£i nghiá»‡m Ä‘á»‘i khÃ¡ng thÃº vá»‹ vÃ  thá»ƒ hiá»‡n kháº£ nÄƒng thiáº¿t káº¿ há»‡ thá»‘ng linh hoáº¡t.

Tá»« nhá»¯ng lÃ½ do trÃªn, nhÃ³m Ä‘Ã£ lá»±a chá»n Ä‘á» tÃ i **"XÃ¢y dá»±ng game Pacman 2D báº±ng ngÃ´n ngá»¯ Java"** Ä‘á»ƒ thá»±c hiá»‡n Ä‘á»“ Ã¡n mÃ´n há»c.

### 1.2. Má»¥c tiÃªu Ä‘á» tÃ i

**Má»¥c tiÃªu tá»•ng quÃ¡t:**
XÃ¢y dá»±ng má»™t á»©ng dá»¥ng game Pacman 2D hoÃ n chá»‰nh sá»­ dá»¥ng ngÃ´n ngá»¯ láº­p trÃ¬nh Java, Ã¡p dá»¥ng kiáº¿n thá»©c láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng vÃ  cÃ¡c ká»¹ thuáº­t phÃ¡t triá»ƒn game cÆ¡ báº£n.

**Má»¥c tiÃªu cá»¥ thá»ƒ:**

1. Thiáº¿t káº¿ vÃ  cÃ i Ä‘áº·t kiáº¿n trÃºc game theo mÃ´ hÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng vá»›i cÃ¡c lá»›p Ä‘Æ°á»£c phÃ¢n chia rÃµ rÃ ng theo chá»©c nÄƒng (entity, ghost, tile, main).
2. XÃ¢y dá»±ng há»‡ thá»‘ng báº£n Ä‘á»“ (map) dá»±a trÃªn tile-based, há»— trá»£ náº¡p nhiá»u báº£n Ä‘á»“ khÃ¡c nhau tá»« file dá»¯ liá»‡u.
3. Láº­p trÃ¬nh trÃ­ tuá»‡ nhÃ¢n táº¡o (AI) cho 4 con ma (Ghost) vá»›i cÃ¡c chiáº¿n thuáº­t truy Ä‘uá»•i riÃªng biá»‡t, mÃ´ phá»ng trung thá»±c theo game gá»‘c.
4. CÃ i Ä‘áº·t há»‡ thá»‘ng chuyá»ƒn Ä‘á»•i tráº¡ng thÃ¡i game hoÃ n chá»‰nh: Title â†’ Setting â†’ Ready â†’ Play â†’ Pause â†’ Game Over / Win.
5. PhÃ¡t triá»ƒn cháº¿ Ä‘á»™ chÆ¡i 2 ngÆ°á»i (2P mode) cho phÃ©p ngÆ°á»i chÆ¡i thá»© hai Ä‘iá»u khiá»ƒn Ghost.
6. Thiáº¿t káº¿ giao diá»‡n ngÆ°á»i dÃ¹ng (UI) bao gá»“m menu chÃ­nh, mÃ n hÃ¬nh cÃ i Ä‘áº·t, HUD hiá»ƒn thá»‹ Ä‘iá»ƒm sá»‘ vÃ  máº¡ng sá»‘ng.
7. TÃ­ch há»£p há»‡ thá»‘ng Ã¢m thanh vá»›i nháº¡c ná»n vÃ  hiá»‡u á»©ng Ã¢m thanh.

### 1.3. Pháº¡m vi Ä‘á» tÃ i

- **Ná»n táº£ng:** Desktop (Windows/Linux/MacOS) â€” cháº¡y trÃªn JVM.
- **NgÃ´n ngá»¯:** Java (JDK 8+).
- **ThÆ° viá»‡n Ä‘á»“ há»a:** Java Swing (JPanel, Graphics2D).
- **Ã‚m thanh:** Java Sound API (javax.sound).
- **Sá»‘ lÆ°á»£ng báº£n Ä‘á»“:** 6 báº£n Ä‘á»“ (Classic, Map01, World01-03, Interior01).
- **Cháº¿ Ä‘á»™ chÆ¡i:** 1 ngÆ°á»i chÆ¡i vÃ  2 ngÆ°á»i chÆ¡i.
- **Äá»™ khÃ³:** 3 má»©c (Easy, Normal, Hard).

### 1.4. PhÆ°Æ¡ng phÃ¡p nghiÃªn cá»©u

- NghiÃªn cá»©u tÃ i liá»‡u vá» láº­p trÃ¬nh game 2D, kiáº¿n trÃºc game loop, vÃ  thuáº­t toÃ¡n AI cho ghost trong Pacman.
- PhÃ¢n tÃ­ch game Pacman gá»‘c (1980) Ä‘á»ƒ hiá»ƒu cÆ¡ cháº¿ gameplay, hÃ nh vi ghost, vÃ  cÃ¡c quy táº¯c trÃ² chÆ¡i.
- Ãp dá»¥ng phÆ°Æ¡ng phÃ¡p láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng (OOP) vá»›i cÃ¡c nguyÃªn lÃ½ SOLID.
- Thiáº¿t káº¿ há»‡ thá»‘ng theo mÃ´ hÃ¬nh phÃ¢n táº§ng (layered architecture).
- Kiá»ƒm thá»­ thá»§ cÃ´ng (manual testing) qua cÃ¡c ká»‹ch báº£n chÆ¡i game.

### 1.5. Bá»‘ cá»¥c bÃ¡o cÃ¡o

BÃ¡o cÃ¡o gá»“m 7 chÆ°Æ¡ng:
- **ChÆ°Æ¡ng 1 â€” Má»Ÿ Ä‘áº§u:** TrÃ¬nh bÃ y lÃ½ do, má»¥c tiÃªu, pháº¡m vi vÃ  phÆ°Æ¡ng phÃ¡p nghiÃªn cá»©u.
- **ChÆ°Æ¡ng 2 â€” Tá»•ng quan:** Giá»›i thiá»‡u tá»•ng quan vá» game Pacman vÃ  cÃ¡c cÃ´ng trÃ¬nh liÃªn quan.
- **ChÆ°Æ¡ng 3 â€” CÆ¡ sá»Ÿ lÃ½ thuyáº¿t:** TrÃ¬nh bÃ y ná»n táº£ng lÃ½ thuyáº¿t vÃ  cÃ´ng nghá»‡ sá»­ dá»¥ng.
- **ChÆ°Æ¡ng 4 â€” PhÃ¢n tÃ­ch vÃ  thiáº¿t káº¿:** MÃ´ táº£ kiáº¿n trÃºc há»‡ thá»‘ng, sÆ¡ Ä‘á»“ lá»›p, vÃ  thiáº¿t káº¿ chi tiáº¿t.
- **ChÆ°Æ¡ng 5 â€” Triá»ƒn khai vÃ  cÃ i Ä‘áº·t:** Chi tiáº¿t cÃ i Ä‘áº·t tá»«ng module chá»©c nÄƒng.
- **ChÆ°Æ¡ng 6 â€” Kiá»ƒm thá»­ vÃ  Ä‘Ã¡nh giÃ¡:** Káº¿t quáº£ kiá»ƒm thá»­ vÃ  Ä‘Ã¡nh giÃ¡ sáº£n pháº©m.
- **ChÆ°Æ¡ng 7 â€” Káº¿t luáº­n:** Tá»•ng káº¿t vÃ  hÆ°á»›ng phÃ¡t triá»ƒn tÆ°Æ¡ng lai.

---

## CHÆ¯Æ NG 2: Tá»”NG QUAN Vá»€ Äá»€ TÃ€I

### 2.1. Giá»›i thiá»‡u vá» game Pacman

Pacman (ãƒ‘ãƒƒã‚¯ãƒžãƒ³) lÃ  tá»±a game arcade Ä‘Æ°á»£c phÃ¡t triá»ƒn bá»Ÿi Toru Iwatani táº¡i Namco vÃ  ra máº¯t láº§n Ä‘áº§u táº¡i Nháº­t Báº£n vÃ o ngÃ y 22 thÃ¡ng 5 nÄƒm 1980. Game nhanh chÃ³ng trá»Ÿ thÃ nh hiá»‡n tÆ°á»£ng toÃ n cáº§u vÃ  Ä‘Æ°á»£c coi lÃ  má»™t trong nhá»¯ng tá»±a game cÃ³ áº£nh hÆ°á»Ÿng lá»›n nháº¥t trong lá»‹ch sá»­ ngÃ nh cÃ´ng nghiá»‡p game.

**Luáº­t chÆ¡i cÆ¡ báº£n:**
- NgÆ°á»i chÆ¡i Ä‘iá»u khiá»ƒn nhÃ¢n váº­t Pacman di chuyá»ƒn trong mÃª cung.
- Má»¥c tiÃªu lÃ  Äƒn háº¿t táº¥t cáº£ cÃ¡c cháº¥m nhá» (dots) trÃªn báº£n Ä‘á»“ Ä‘á»ƒ qua mÃ n.
- Trong mÃª cung cÃ³ 4 con ma (Ghost) liÃªn tá»¥c truy Ä‘uá»•i Pacman.
- Náº¿u bá»‹ Ghost cháº¡m vÃ o, Pacman máº¥t má»™t máº¡ng.
- CÃ³ 4 viÃªn nÄƒng lÆ°á»£ng lá»›n (Power Pellet); khi Äƒn, Ghost chuyá»ƒn sang tráº¡ng thÃ¡i hoáº£ng sá»£ (Frightened) vÃ  Pacman cÃ³ thá»ƒ Äƒn Ghost Ä‘á»ƒ ghi Ä‘iá»ƒm.
- Ghost bá»‹ Äƒn sáº½ chá»‰ cÃ²n cáº·p máº¯t vÃ  quay vá» nhÃ  ma (Ghost House) Ä‘á»ƒ há»“i sinh.

**Há»‡ thá»‘ng Ä‘iá»ƒm:**
- Cháº¥m nhá» (Dot): 10 Ä‘iá»ƒm
- ViÃªn nÄƒng lÆ°á»£ng (Power Pellet): 50 Ä‘iá»ƒm
- Ä‚n Ghost: 200, 400, 800, 1600 Ä‘iá»ƒm (nhÃ¢n Ä‘Ã´i liÃªn tiáº¿p)

### 2.2. Há»‡ thá»‘ng Ghost AI trong Pacman gá»‘c

Má»™t trong nhá»¯ng yáº¿u tá»‘ táº¡o nÃªn sá»± thÃ nh cÃ´ng cá»§a Pacman lÃ  há»‡ thá»‘ng AI tinh vi cho 4 con ma, má»—i con cÃ³ tÃ­nh cÃ¡ch vÃ  chiáº¿n thuáº­t truy Ä‘uá»•i riÃªng:

| Ghost | MÃ u sáº¯c | Biá»‡t danh | Chiáº¿n thuáº­t |
|-------|---------|------------|-------------|
| **Blinky** | Äá» | Shadow | Truy Ä‘uá»•i trá»±c tiáº¿p â€” nháº¯m tháº³ng vÃ o vá»‹ trÃ­ hiá»‡n táº¡i cá»§a Pacman |
| **Pinky** | Há»“ng | Speedy | Phá»¥c kÃ­ch â€” nháº¯m vÃ o 4 Ã´ phÃ­a trÆ°á»›c Pacman theo hÆ°á»›ng di chuyá»ƒn |
| **Inky** | Xanh lam | Bashful | Phá»‘i há»£p â€” sá»­ dá»¥ng vá»‹ trÃ­ Blinky Ä‘á»ƒ tÃ­nh toÃ¡n má»¥c tiÃªu phá»©c táº¡p |
| **Clyde** | Cam | Pokey | Tháº¥t thÆ°á»ng â€” truy Ä‘uá»•i khi á»Ÿ xa (>8 Ã´), rÃºt lui khi á»Ÿ gáº§n |

Ghost hoáº¡t Ä‘á»™ng theo chu ká»³ xen káº½ giá»¯a hai cháº¿ Ä‘á»™:
- **Scatter Mode:** Má»—i Ghost di chuyá»ƒn vá» gÃ³c riÃªng cá»§a mÃ¬nh trÃªn báº£n Ä‘á»“.
- **Chase Mode:** Ghost truy Ä‘uá»•i Pacman theo chiáº¿n thuáº­t riÃªng.

### 2.3. CÃ¡c cÃ´ng trÃ¬nh liÃªn quan

Nhiá»u phiÃªn báº£n Pacman Ä‘Ã£ Ä‘Æ°á»£c tÃ¡i táº¡o trÃªn cÃ¡c ná»n táº£ng vÃ  ngÃ´n ngá»¯ láº­p trÃ¬nh khÃ¡c nhau:

- **Pacman trÃªn Python/Pygame:** CÃ¡c dá»± Ã¡n mÃ£ nguá»“n má»Ÿ trÃªn GitHub sá»­ dá»¥ng Python vÃ  thÆ° viá»‡n Pygame Ä‘á»ƒ xÃ¢y dá»±ng game Pacman, thÆ°á»ng táº­p trung vÃ o giáº£ng dáº¡y láº­p trÃ¬nh game cÆ¡ báº£n.
- **Pacman trÃªn Unity/C#:** CÃ¡c phiÃªn báº£n 3D vÃ  2D Ä‘Æ°á»£c phÃ¡t triá»ƒn báº±ng Unity Engine, táº­n dá»¥ng há»‡ thá»‘ng physics vÃ  rendering cÃ³ sáºµn.
- **Pacman trÃªn JavaScript/HTML5:** CÃ¡c phiÃªn báº£n web-based cháº¡y trá»±c tiáº¿p trÃªn trÃ¬nh duyá»‡t.
- **UC Berkeley CS188 - Pacman AI Projects:** Dá»± Ã¡n ná»•i tiáº¿ng trong giÃ¡o dá»¥c AI, sá»­ dá»¥ng game Pacman lÃ m mÃ´i trÆ°á»ng Ä‘á»ƒ dáº¡y cÃ¡c thuáº­t toÃ¡n tÃ¬m kiáº¿m, reinforcement learning.

**Äiá»ƒm khÃ¡c biá»‡t cá»§a Ä‘á»“ Ã¡n:**
Dá»± Ã¡n nÃ y tÃ¡i táº¡o game Pacman sá»­ dá»¥ng Java thuáº§n (Pure Java) vá»›i thÆ° viá»‡n Swing, khÃ´ng phá»¥ thuá»™c vÃ o game engine hay framework bÃªn ngoÃ i. Äáº·c biá»‡t, dá»± Ã¡n bá»• sung cháº¿ Ä‘á»™ chÆ¡i 2 ngÆ°á»i â€” má»™t tÃ­nh nÄƒng khÃ´ng cÃ³ trong game gá»‘c â€” vÃ  há»— trá»£ 6 báº£n Ä‘á»“ vá»›i 3 má»©c Ä‘á»™ khÃ³, mang Ä‘áº¿n tráº£i nghiá»‡m phong phÃº hÆ¡n.

---

## CHÆ¯Æ NG 3: CÆ  Sá»ž LÃ THUYáº¾T VÃ€ CÃ”NG NGHá»† Sá»¬ Dá»¤NG

### 3.1. Láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng (OOP)

Láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng lÃ  phÆ°Æ¡ng phÃ¡p láº­p trÃ¬nh dá»±a trÃªn khÃ¡i niá»‡m "Ä‘á»‘i tÆ°á»£ng" (object), trong Ä‘Ã³ má»—i Ä‘á»‘i tÆ°á»£ng chá»©a dá»¯ liá»‡u (thuá»™c tÃ­nh) vÃ  mÃ£ lá»‡nh (phÆ°Æ¡ng thá»©c). Bá»‘n tÃ­nh cháº¥t cÆ¡ báº£n cá»§a OOP Ä‘Æ°á»£c Ã¡p dá»¥ng trong dá»± Ã¡n:

**TÃ­nh Ä‘Ã³ng gÃ³i (Encapsulation):**
Má»—i lá»›p trong dá»± Ã¡n Ä‘Ã³ng gÃ³i dá»¯ liá»‡u vÃ  hÃ nh vi riÃªng. VÃ­ dá»¥, lá»›p `Player` chá»©a toÃ n bá»™ thÃ´ng tin vá» vá»‹ trÃ­, hÆ°á»›ng di chuyá»ƒn, tráº¡ng thÃ¡i hoáº¡t áº£nh miá»‡ng, vÃ  phÆ°Æ¡ng thá»©c cáº­p nháº­t/váº½ cá»§a nhÃ¢n váº­t Pacman. Lá»›p `Ghost` Ä‘Ã³ng gÃ³i tráº¡ng thÃ¡i AI, mÃ u sáº¯c, vÃ  logic di chuyá»ƒn.

**TÃ­nh káº¿ thá»«a (Inheritance):**
Há»‡ thá»‘ng thá»±c thá»ƒ sá»­ dá»¥ng káº¿ thá»«a nhiá»u cáº¥p:
- `Entity` (lá»›p cha) â†’ `Player` (nhÃ¢n váº­t ngÆ°á»i chÆ¡i)
- `Entity` â†’ `Ghost` (lá»›p ma cÆ¡ sá»Ÿ) â†’ `Blinky`, `Pinky`, `Inky`, `Clyde` (cÃ¡c lá»›p ma cá»¥ thá»ƒ)

Nhá» káº¿ thá»«a, cÃ¡c lá»›p con tÃ¡i sá»­ dá»¥ng cÃ¡c phÆ°Æ¡ng thá»©c chung nhÆ° `move()`, `tunnelWrap()`, `setGridPosition()` tá»« lá»›p `Entity`, Ä‘á»“ng thá»i ghi Ä‘Ã¨ (override) cÃ¡c phÆ°Æ¡ng thá»©c riÃªng.

**TÃ­nh Ä‘a hÃ¬nh (Polymorphism):**
Má»—i lá»›p Ghost con ghi Ä‘Ã¨ cÃ¡c phÆ°Æ¡ng thá»©c `getChaseTargetX()` vÃ  `getChaseTargetY()` Ä‘á»ƒ cÃ i Ä‘áº·t chiáº¿n thuáº­t truy Ä‘uá»•i riÃªng. Khi `GamePanel` gá»i `ghost.update()`, hÃ nh vi cá»¥ thá»ƒ Ä‘Æ°á»£c quyáº¿t Ä‘á»‹nh bá»Ÿi kiá»ƒu thá»±c táº¿ cá»§a Ä‘á»‘i tÆ°á»£ng (Blinky, Pinky, Inky, hoáº·c Clyde).

**TÃ­nh trá»«u tÆ°á»£ng (Abstraction):**
Lá»›p `Entity` cung cáº¥p cÃ¡c phÆ°Æ¡ng thá»©c trá»«u tÆ°á»£ng `update()` vÃ  `draw()` mÃ  cÃ¡c lá»›p con pháº£i cÃ i Ä‘áº·t. `CollisionChecker` trá»«u tÆ°á»£ng hÃ³a logic kiá»ƒm tra va cháº¡m, cho phÃ©p cÃ¡c thá»±c thá»ƒ khÃ´ng cáº§n quan tÃ¢m Ä‘áº¿n chi tiáº¿t cÃ i Ä‘áº·t bÃªn dÆ°á»›i.

### 3.2. Kiáº¿n trÃºc Game Loop

Game loop lÃ  vÃ²ng láº·p chÃ­nh Ä‘iá»u khiá»ƒn toÃ n bá»™ hoáº¡t Ä‘á»™ng cá»§a game. Trong dá»± Ã¡n, game loop Ä‘Æ°á»£c cÃ i Ä‘áº·t theo mÃ´ hÃ¬nh **Fixed Time Step** vá»›i tá»‘c Ä‘á»™ 60 FPS (frames per second):

```
while (gameThread != null) {
    1. TÃ­nh delta time
    2. Náº¿u delta >= 1:
       a. update()  â†’ Cáº­p nháº­t logic game
       b. repaint() â†’ Váº½ láº¡i mÃ n hÃ¬nh
       c. delta--
}
```

**Æ¯u Ä‘iá»ƒm cá»§a mÃ´ hÃ¬nh Fixed Time Step:**
- Äáº£m báº£o tá»‘c Ä‘á»™ game Ä‘á»“ng nháº¥t trÃªn má»i cáº¥u hÃ¬nh pháº§n cá»©ng.
- Logic game khÃ´ng phá»¥ thuá»™c vÃ o tá»‘c Ä‘á»™ render.
- Dá»… dÃ ng tÃ¡i táº¡o vÃ  debug hÃ nh vi game.

Trong má»—i frame, hÃ m `update()` thá»±c hiá»‡n tuáº§n tá»±:
1. Cáº­p nháº­t cháº¿ Ä‘á»™ Ghost (Scatter/Chase cycling)
2. Cáº­p nháº­t vá»‹ trÃ­ Player
3. Kiá»ƒm tra Äƒn cháº¥m (dot eating)
4. Cáº­p nháº­t vá»‹ trÃ­ táº¥t cáº£ Ghost
5. Kiá»ƒm tra va cháº¡m Ghost-Player
6. Cáº­p nháº­t bá»™ Ä‘áº¿m Power Pellet

### 3.3. Há»‡ thá»‘ng Tile-Based Map

Tile-based map lÃ  ká»¹ thuáº­t phá»• biáº¿n trong game 2D, chia báº£n Ä‘á»“ thÃ nh lÆ°á»›i Ã´ vuÃ´ng (tile) cÃ³ kÃ­ch thÆ°á»›c cá»‘ Ä‘á»‹nh. Má»—i Ã´ Ä‘Æ°á»£c Ä‘áº¡i diá»‡n bá»Ÿi má»™t sá»‘ nguyÃªn xÃ¡c Ä‘á»‹nh loáº¡i Ä‘á»‹a hÃ¬nh:

| MÃ£ sá»‘ | Loáº¡i tile | MÃ´ táº£ |
|--------|-----------|-------|
| 0 | Outside | VÃ¹ng ngoÃ i báº£n Ä‘á»“ (mÃ u Ä‘en) |
| 1 | Wall | TÆ°á»ng â€” khÃ´ng thá»ƒ Ä‘i qua |
| 2 | Dot | ÄÆ°á»ng Ä‘i cÃ³ cháº¥m nhá» |
| 3 | Power Pellet | ÄÆ°á»ng Ä‘i cÃ³ viÃªn nÄƒng lÆ°á»£ng |
| 4 | Ghost House | Khu vá»±c nhÃ  ma |
| 5 | Empty Path | ÄÆ°á»ng Ä‘i trá»‘ng |
| 6 | Ghost Door | Cá»­a nhÃ  ma â€” chá»‰ Ghost Ä‘i qua Ä‘Æ°á»£c |

Báº£n Ä‘á»“ Ä‘Æ°á»£c lÆ°u dÆ°á»›i dáº¡ng file text vá»›i ma tráº­n sá»‘ 28Ã—30, má»—i sá»‘ cÃ¡ch nhau báº±ng khoáº£ng tráº¯ng. KÃ­ch thÆ°á»›c má»—i tile lÃ  24Ã—24 pixel, táº¡o nÃªn mÃ n hÃ¬nh game cÃ³ Ä‘á»™ phÃ¢n giáº£i 672Ã—792 pixel (bao gá»“m pháº§n HUD).

### 3.4. Thuáº­t toÃ¡n AI cho Ghost

#### 3.4.1. Target Tile Algorithm

Ghost AI trong Pacman sá»­ dá»¥ng thuáº­t toÃ¡n **Target Tile** â€” táº¡i má»—i giao lá»™ (intersection), Ghost tÃ­nh khoáº£ng cÃ¡ch Euclidean tá»« tá»«ng Ã´ ká» (trá»« hÆ°á»›ng ngÆ°á»£c láº¡i) Ä‘áº¿n Ã´ má»¥c tiÃªu (target tile), sau Ä‘Ã³ chá»n hÆ°á»›ng cÃ³ khoáº£ng cÃ¡ch ngáº¯n nháº¥t:

```
distance = âˆš((nextCol - targetX)Â² + (nextRow - targetY)Â²)
```

Æ¯u tiÃªn hÆ°á»›ng khi khoáº£ng cÃ¡ch báº±ng nhau: Up â†’ Left â†’ Down â†’ Right.

#### 3.4.2. Chiáº¿n thuáº­t truy Ä‘uá»•i riÃªng biá»‡t

**Blinky (Red) â€” Direct Chase:**
- Target = vá»‹ trÃ­ hiá»‡n táº¡i cá»§a Pacman `(player.gridX, player.gridY)`
- ÄÃ¢y lÃ  chiáº¿n thuáº­t Ä‘Æ¡n giáº£n nháº¥t nhÆ°ng hiá»‡u quáº£, táº¡o Ã¡p lá»±c trá»±c tiáº¿p lÃªn ngÆ°á»i chÆ¡i.

**Pinky (Pink) â€” Ambush:**
- Target = 4 Ã´ phÃ­a trÆ°á»›c Pacman theo hÆ°á»›ng di chuyá»ƒn
- `targetX = player.gridX + dx(player.direction) Ã— 4`
- `targetY = player.gridY + dy(player.direction) Ã— 4`
- Äáº·c biá»‡t: khi Pacman hÆ°á»›ng lÃªn, targetX cÅ©ng bá»‹ lá»‡ch sang trÃ¡i 4 Ã´ (mÃ´ phá»ng bug overflow trong game gá»‘c).

**Inky (Cyan) â€” Flanking:**
- Sá»­ dá»¥ng vá»‹ trÃ­ cá»§a Blinky Ä‘á»ƒ tÃ­nh target:
  1. Láº¥y Ä‘iá»ƒm A = 2 Ã´ phÃ­a trÆ°á»›c Pacman
  2. TÃ­nh vector tá»« Blinky Ä‘áº¿n A
  3. Target = A + vector (nhÃ¢n Ä‘Ã´i khoáº£ng cÃ¡ch)
- `targetX = aheadX + (aheadX - blinky.gridX)`
- Chiáº¿n thuáº­t nÃ y táº¡o ra hÃ nh vi "gá»ng kÃ¬m" khi phá»‘i há»£p vá»›i Blinky.

**Clyde (Orange) â€” Conditional:**
- TÃ­nh khoáº£ng cÃ¡ch tá»« Clyde Ä‘áº¿n Pacman
- Náº¿u khoáº£ng cÃ¡ch > 8 Ã´: Target = vá»‹ trÃ­ Pacman (truy Ä‘uá»•i)
- Náº¿u khoáº£ng cÃ¡ch â‰¤ 8 Ã´: Target = gÃ³c scatter (rÃºt lui)
- HÃ nh vi "nhÃ¡t gan" táº¡o sá»± khÃ´ng thá»ƒ Ä‘oÃ¡n trÆ°á»›c.

#### 3.4.3. Cháº¿ Ä‘á»™ Frightened

Khi Pacman Äƒn Power Pellet, táº¥t cáº£ Ghost chuyá»ƒn sang tráº¡ng thÃ¡i Frightened:
- Ghost di chuyá»ƒn cháº­m hÆ¡n (speed = 2 thay vÃ¬ 3).
- Táº¡i giao lá»™, Ghost chá»n hÆ°á»›ng ngáº«u nhiÃªn (random direction).
- Ghost Ä‘á»•i mÃ u xanh dÆ°Æ¡ng vÃ  hiá»ƒn thá»‹ khuÃ´n máº·t hoáº£ng sá»£.
- Pacman cÃ³ thá»ƒ Äƒn Ghost Ä‘á»ƒ ghi Ä‘iá»ƒm (200 â†’ 400 â†’ 800 â†’ 1600 Ä‘iá»ƒm).
- Khi háº¿t thá»i gian, Ghost nháº¥p nhÃ¡y tráº¯ng/xanh Ä‘á»ƒ cáº£nh bÃ¡o.

### 3.5. CÃ´ng nghá»‡ sá»­ dá»¥ng

#### 3.5.1. Java SE vÃ  JDK

Java lÃ  ngÃ´n ngá»¯ láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng, Ä‘a ná»n táº£ng, Ä‘Æ°á»£c phÃ¡t triá»ƒn bá»Ÿi Sun Microsystems (nay thuá»™c Oracle). Dá»± Ã¡n sá»­ dá»¥ng Java SE (Standard Edition) vá»›i JDK 8 trá»Ÿ lÃªn.

Æ¯u Ä‘iá»ƒm khi sá»­ dá»¥ng Java cho phÃ¡t triá»ƒn game:
- **Äa ná»n táº£ng:** "Write once, run anywhere" â€” game cháº¡y trÃªn má»i há»‡ Ä‘iá»u hÃ nh cÃ³ JVM.
- **Quáº£n lÃ½ bá»™ nhá»› tá»± Ä‘á»™ng:** Garbage Collector giÃºp trÃ¡nh memory leak.
- **ThÆ° viá»‡n phong phÃº:** Java Swing, AWT, vÃ  Java Sound API Ä‘Ã¡p á»©ng Ä‘á»§ nhu cáº§u.
- **Há»— trá»£ Ä‘a luá»“ng:** Lá»›p `Thread` vÃ  `Runnable` cho game loop.

#### 3.5.2. Java Swing vÃ  Graphics2D

**Java Swing** lÃ  bá»™ thÆ° viá»‡n GUI (Graphical User Interface) cá»§a Java, cung cáº¥p cÃ¡c thÃ nh pháº§n giao diá»‡n nháº¹ (lightweight components):
- `JFrame`: Cá»­a sá»• chÃ­nh cá»§a á»©ng dá»¥ng.
- `JPanel`: Panel chá»©a ná»™i dung game, há»— trá»£ custom painting thÃ´ng qua `paintComponent()`.

**Graphics2D** lÃ  lá»›p má»Ÿ rá»™ng cá»§a Graphics trong Java AWT, cung cáº¥p kháº£ nÄƒng váº½ 2D nÃ¢ng cao:
- Váº½ hÃ¬nh dáº¡ng: `fillRect()`, `fillArc()`, `fillOval()`, `fillPolygon()`
- Váº½ text: `drawString()` vá»›i `Font` tÃ¹y chá»‰nh
- Gradient: `GradientPaint` cho hiá»‡u á»©ng ná»n
- Anti-aliasing: `RenderingHints.KEY_ANTIALIASING` cho Ä‘Æ°á»ng viá»n mÆ°á»£t
- Xá»­ lÃ½ áº£nh: `drawImage()` cho sprite/texture

#### 3.5.3. Java Sound API

Há»‡ thá»‘ng Ã¢m thanh sá»­ dá»¥ng `javax.sound.sampled`:
- `AudioInputStream`: Äá»c file Ã¢m thanh WAV.
- `Clip`: PhÃ¡t vÃ  láº·p (loop) Ã¢m thanh.
- `FloatControl`: Äiá»u chá»‰nh Ã¢m lÆ°á»£ng vá»›i 6 má»©c.
- Há»— trá»£ phÃ¡t Ä‘á»“ng thá»i nháº¡c ná»n (background music) vÃ  hiá»‡u á»©ng (sound effects) trÃªn cÃ¡c `Clip` riÃªng biá»‡t.

#### 3.5.4. Há»‡ thá»‘ng tÃ i nguyÃªn (Resources)

TÃ i nguyÃªn game Ä‘Æ°á»£c tá»• chá»©c trong thÆ° má»¥c `res/`:
- `res/map/`: 6 file báº£n Ä‘á»“ dáº¡ng text (ma tráº­n sá»‘ 28Ã—30)
- `res/UI/`: 9 file áº£nh PNG cho giao diá»‡n (ghost sprites, pacman, trÃ¡i cÃ¢y)
- `res/sound/`: 9 file Ã¢m thanh WAV (nháº¡c ná»n, hiá»‡u á»©ng)
- `res/font/`: 1 file font TTF tÃ¹y chá»‰nh (MaruMonica)
## CHÆ¯Æ NG 4: PHÃ‚N TÃCH VÃ€ THIáº¾T Káº¾ Há»† THá»NG

### 4.1. Kiáº¿n trÃºc tá»•ng thá»ƒ

Dá»± Ã¡n Ä‘Æ°á»£c tá»• chá»©c theo kiáº¿n trÃºc phÃ¢n táº§ng (layered architecture) vá»›i 4 package chÃ­nh:

```
src/
â”œâ”€â”€ main/          â† Táº§ng Ä‘iá»u khiá»ƒn & há»‡ thá»‘ng
â”‚   â”œâ”€â”€ Main.java            (Entry point)
â”‚   â”œâ”€â”€ GamePanel.java       (Game engine - vÃ²ng láº·p, logic)
â”‚   â”œâ”€â”€ KeyHandler.java      (Xá»­ lÃ½ phÃ­m)
â”‚   â”œâ”€â”€ CollisionChecker.java(Kiá»ƒm tra va cháº¡m)
â”‚   â”œâ”€â”€ UI.java              (Giao diá»‡n ngÆ°á»i dÃ¹ng)
â”‚   â””â”€â”€ Sound.java           (Há»‡ thá»‘ng Ã¢m thanh)
â”œâ”€â”€ entity/        â† Táº§ng thá»±c thá»ƒ
â”‚   â”œâ”€â”€ Entity.java          (Lá»›p cÆ¡ sá»Ÿ)
â”‚   â””â”€â”€ Player.java          (NhÃ¢n váº­t Pacman)
â”œâ”€â”€ ghost/         â† Táº§ng AI Ghost
â”‚   â”œâ”€â”€ Ghost.java           (Lá»›p Ghost cÆ¡ sá»Ÿ)
â”‚   â”œâ”€â”€ Blinky.java          (Ghost Ä‘á»)
â”‚   â”œâ”€â”€ Pinky.java           (Ghost há»“ng)
â”‚   â”œâ”€â”€ Inky.java            (Ghost xanh)
â”‚   â””â”€â”€ Clyde.java           (Ghost cam)
â””â”€â”€ tile/          â† Táº§ng báº£n Ä‘á»“
    â”œâ”€â”€ Tile.java            (Äá»‘i tÆ°á»£ng tile)
    â””â”€â”€ TileManager.java     (Quáº£n lÃ½ báº£n Ä‘á»“)
```

Tá»•ng cá»™ng: **15 file Java**, khoáº£ng **2,500 dÃ²ng mÃ£ nguá»“n**.

### 4.2. SÆ¡ Ä‘á»“ lá»›p (Class Diagram)

```
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                    â”‚    Entity    â”‚
                    â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
                    â”‚ worldX, worldYâ”‚
                    â”‚ gridX, gridY â”‚
                    â”‚ direction    â”‚
                    â”‚ speed        â”‚
                    â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
                    â”‚ move()       â”‚
                    â”‚ tunnelWrap() â”‚
                    â”‚ snapToGrid() â”‚
                    â”‚ update()     â”‚
                    â”‚ draw()       â”‚
                    â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”˜
                           â”‚
              â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
              â”‚                         â”‚
      â”Œâ”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”        â”Œâ”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”
      â”‚    Player     â”‚        â”‚     Ghost     â”‚
      â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚        â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
      â”‚ nextDirection â”‚        â”‚ state         â”‚
      â”‚ mouthAngle    â”‚        â”‚ ghostColor    â”‚
      â”‚ deathAnimationâ”‚        â”‚ scatterTarget â”‚
      â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚        â”‚ releaseDelay  â”‚
      â”‚ update()      â”‚        â”‚â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”‚
      â”‚ draw()        â”‚        â”‚ updateAI()    â”‚
      â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜        â”‚ setState()    â”‚
                               â”‚ chooseDir..() â”‚
                               â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”˜
                                       â”‚
                    â”Œâ”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”´â”€â”€â”€â”
                    â”‚      â”‚       â”‚        â”‚
                 Blinky  Pinky   Inky    Clyde
                 (Red)  (Pink)  (Cyan)  (Orange)
```

### 4.3. SÆ¡ Ä‘á»“ tráº¡ng thÃ¡i Game (State Diagram)

Game cÃ³ 7 tráº¡ng thÃ¡i chÃ­nh, Ä‘Æ°á»£c quáº£n lÃ½ qua biáº¿n `gameState`:

```
[Title Screen] â”€â”€Enterâ”€â”€â†’ [Setting Screen]
      â”‚                        â”‚
      â”‚                   â”Œâ”€â”€â”€â”€â”´â”€â”€â”€â”€â”
      â”‚                 BACK      START
      â”‚                   â”‚         â”‚
      â”‚â†â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜         â–¼
      â”‚                      [Ready State]
      â”‚                           â”‚
      â”‚                      (2 giÃ¢y)
      â”‚                           â–¼
      â”‚                      [Play State]
      â”‚                       â”‚      â”‚
      â”‚                    P/ESC   dots=0
      â”‚                       â”‚      â”‚
      â”‚                       â–¼      â–¼
      â”‚                [Pause State] [Win State]
      â”‚                  â”‚  â”‚  â”‚       â”‚  â”‚
      â”‚              Cont Rst Menu  Next Menu
      â”‚                â”‚   â”‚   â”‚     â”‚    â”‚
      â”‚                â–¼   â”‚   â”‚     â–¼    â”‚
      â”‚            [Play]  â”‚   â”‚  [Ready] â”‚
      â”‚                    â–¼   â”‚          â”‚
      â”‚              [Ready]   â”‚          â”‚
      â”‚â†â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜â†â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
      â”‚
      â”‚                [Play State]
      â”‚                     â”‚
      â”‚                 lives = 0
      â”‚                     â–¼
      â”‚             [Game Over State]
      â”‚                  â”‚      â”‚
      â”‚               Restart  Menu
      â”‚                  â”‚      â”‚
      â”‚              [Ready]    â”‚
      â”‚â†â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 4.4. SÆ¡ Ä‘á»“ tráº¡ng thÃ¡i Ghost (Ghost State Machine)

Má»—i Ghost cÃ³ 6 tráº¡ng thÃ¡i:

```
[IN_HOUSE] â”€â”€(releaseTimer)â”€â”€â†’ [EXITING_HOUSE]
                                      â”‚
                               (thoÃ¡t khá»i nhÃ )
                                      â–¼
                              â”Œâ”€â”€â†’ [SCATTER] â†â”€â”€â”
                              â”‚        â”‚         â”‚
                          (modeTimer)  â”‚    (modeTimer)
                              â”‚        â–¼         â”‚
                              â””â”€â”€ [CHASE] â”€â”€â”€â”€â”€â”€â”€â”˜
                                   â”‚    â”‚
                             (Power Pellet)
                                   â”‚    â”‚
                                   â–¼    â”‚
                            [FRIGHTENED] â”‚
                                   â”‚    â”‚
                            (Pacman Äƒn) â”‚
                                   â”‚    â”‚
                                   â–¼    â”‚
                              [EATEN] â”€â”€â”˜
                                   â”‚
                           (vá» Ghost House)
                                   â–¼
                           [EXITING_HOUSE]
```

### 4.5. Thiáº¿t káº¿ há»‡ thá»‘ng va cháº¡m (Collision System)

Há»‡ thá»‘ng va cháº¡m hoáº¡t Ä‘á»™ng trÃªn cÆ¡ sá»Ÿ tile-based, kiá»ƒm tra táº¡i má»—i giao lá»™:

**Pacman Collision Rules:**
- CÃ³ thá»ƒ Ä‘i vÃ o: Dot (2), Power Pellet (3), Empty Path (5)
- KhÃ´ng thá»ƒ Ä‘i vÃ o: Outside (0), Wall (1), Ghost House (4), Ghost Door (6)
- Há»— trá»£ Tunnel Wrapping: khi ra khá»i cáº¡nh trÃ¡i/pháº£i báº£n Ä‘á»“

**Ghost Collision Rules:**
- TÆ°á»ng (0, 1): LuÃ´n cháº·n
- Ghost Door (6): Chá»‰ cho phÃ©p khi EXITING_HOUSE hoáº·c EATEN
- Ghost House (4): Chá»‰ cho phÃ©p khi IN_HOUSE, EXITING_HOUSE, hoáº·c EATEN
- CÃ¡c tile khÃ¡c: LuÃ´n cho phÃ©p

**Va cháº¡m Ghost-Player:**
- Kiá»ƒm tra theo khoáº£ng cÃ¡ch pixel: `dx < tileSize Ã— 0.7` vÃ  `dy < tileSize Ã— 0.7`
- Náº¿u Ghost á»Ÿ tráº¡ng thÃ¡i FRIGHTENED â†’ Ghost bá»‹ Äƒn, cá»™ng Ä‘iá»ƒm
- Náº¿u Ghost á»Ÿ SCATTER hoáº·c CHASE â†’ Pacman máº¥t máº¡ng

### 4.6. Thiáº¿t káº¿ há»‡ thá»‘ng giao diá»‡n (UI Design)

#### 4.6.1. Title Screen (MÃ n hÃ¬nh chÃ­nh)
- Ná»n gradient tá»« xanh Ä‘áº­m Ä‘áº¿n tÃ­m
- Logo "PACMAN" vá»›i font MaruMonica, hiá»‡u á»©ng Ä‘á»• bÃ³ng
- HÃ¬nh áº£nh 4 Ghost vÃ  Pacman tá»« file PNG
- 3 nÃºt: START, HOW TO PLAY, EXIT
- NÃºt Ä‘iá»u khiá»ƒn Ã¢m thanh (Music/SFX) gÃ³c pháº£i dÆ°á»›i

#### 4.6.2. Setting Screen (CÃ i Ä‘áº·t)
- Panel bo trÃ²n vá»›i viá»n vÃ ng
- 3 hÃ ng cÃ i Ä‘áº·t: Player (1P/2P), Difficulty (Easy/Normal/Hard), Map (1-6)
- 2 nÃºt: BACK vÃ  START
- Highlight hÃ ng Ä‘ang chá»n báº±ng mÃ u vÃ ng

#### 4.6.3. HUD (Heads-Up Display)
- GÃ³c trÃ¡i trÃªn: SCORE vá»›i Ä‘á»‹nh dáº¡ng 6 chá»¯ sá»‘
- GÃ³c pháº£i trÃªn: LEVEL vÃ  Ä‘á»™ khÃ³
- GÃ³c trÃ¡i dÆ°á»›i: Icon máº¡ng sá»‘ng (hÃ¬nh mÃ¨o Pacman)
- GÃ³c pháº£i dÆ°á»›i: Sá»‘ dots cÃ²n láº¡i vÃ  nÃºt Ã¢m thanh mini

#### 4.6.4. Overlay Screens
- Ready: Hiá»ƒn thá»‹ "READY!" 2 giÃ¢y trÆ°á»›c khi báº¯t Ä‘áº§u
- Pause: Menu 3 tÃ¹y chá»n (Continue/Restart/Menu)
- Game Over: Hiá»ƒn thá»‹ Ä‘iá»ƒm, 2 nÃºt (Restart/Menu)
- Win: Hiá»ƒn thá»‹ Ä‘iá»ƒm, 2 nÃºt (Next Level/Menu)

---

## CHÆ¯Æ NG 5: TRIá»‚N KHAI VÃ€ CÃ€I Äáº¶T

### 5.1. CÃ i Ä‘áº·t Game Engine (GamePanel.java)

`GamePanel` lÃ  lá»›p trung tÃ¢m cá»§a toÃ n bá»™ há»‡ thá»‘ng, káº¿ thá»«a tá»« `JPanel` vÃ  implement `Runnable` Ä‘á»ƒ cháº¡y game loop trÃªn thread riÃªng.

**CÃ¡c thuá»™c tÃ­nh chÃ­nh:**
- `tileSize = 24`: KÃ­ch thÆ°á»›c má»—i Ã´ (pixel)
- `maxScreenCol = 28`, `maxScreenRow = 30`: KÃ­ch thÆ°á»›c báº£n Ä‘á»“ (Ã´)
- `fps = 60`: Tá»‘c Ä‘á»™ khung hÃ¬nh
- `gameState`: Tráº¡ng thÃ¡i hiá»‡n táº¡i (0-6)
- `score`, `lives`, `level`: Dá»¯ liá»‡u trÃ² chÆ¡i
- `powerPelletActive`, `frightTimer`: Quáº£n lÃ½ Power Pellet
- `ghostMode`, `modeTimer`, `modePhase`: Chu ká»³ Ghost mode

**Game Loop (`run()`):**
```java
double drawInterval = 1000000000.0 / fps;  // ~16.67ms
double delta = 0;
long lastTime = System.nanoTime();

while (gameThread != null) {
    long currentTime = System.nanoTime();
    delta += (currentTime - lastTime) / drawInterval;
    lastTime = currentTime;
    if (delta >= 1) {
        update();    // Cáº­p nháº­t logic
        repaint();   // Váº½ láº¡i mÃ n hÃ¬nh
        delta--;
    }
}
```

**PhÆ°Æ¡ng thá»©c `updatePlay()`:**
Xá»­ lÃ½ logic chÆ¡i game theo thá»© tá»±:
1. Kiá»ƒm tra death pause (táº¡m dá»«ng khi máº¥t máº¡ng)
2. Cáº­p nháº­t Ghost mode cycling (Scatter â†” Chase)
3. Cáº­p nháº­t Player
4. Kiá»ƒm tra Äƒn cháº¥m (dot eating)
5. Cáº­p nháº­t táº¥t cáº£ Ghost
6. Kiá»ƒm tra va cháº¡m Ghost-Player
7. Cáº­p nháº­t bá»™ Ä‘áº¿m Power Pellet

**CÃ i Ä‘áº·t Ä‘á»™ khÃ³ (`applyDifficulty()`):**

| Thuá»™c tÃ­nh | Easy | Normal | Hard |
|-----------|------|--------|------|
| Ghost Speed | 2 | 3 | 3 |
| Fright Duration | 480 frames (8s) | 360 frames (6s) | 240 frames (4s) |
| Scatter Duration | Máº·c Ä‘á»‹nh | Máº·c Ä‘á»‹nh | RÃºt ngáº¯n |

### 5.2. CÃ i Ä‘áº·t lá»›p Entity (Entity.java)

`Entity` lÃ  lá»›p cÆ¡ sá»Ÿ cho má»i thá»±c thá»ƒ di chuyá»ƒn trong game.

**Há»‡ tá»a Ä‘á»™ kÃ©p:**
- **Pixel-based:** `worldX`, `worldY` â€” vá»‹ trÃ­ chÃ­nh xÃ¡c theo pixel, dÃ¹ng cho rendering vÃ  va cháº¡m.
- **Grid-based:** `gridX`, `gridY` â€” vá»‹ trÃ­ trÃªn lÆ°á»›i, dÃ¹ng cho logic AI vÃ  kiá»ƒm tra tile.

Chuyá»ƒn Ä‘á»•i: `worldX = gridX Ã— tileSize`, `worldY = gridY Ã— tileSize`

**PhÆ°Æ¡ng thá»©c `snapToGrid()`:**
Khi Ghost chuyá»ƒn tráº¡ng thÃ¡i (vÃ­ dá»¥: tá»« FRIGHTENED sang EATEN), tá»‘c Ä‘á»™ thay Ä‘á»•i cÃ³ thá»ƒ gÃ¢y lá»‡ch vá»‹ trÃ­. `snapToGrid()` Ä‘Æ°a entity vá» vá»‹ trÃ­ tile gáº§n nháº¥t:
```java
gridX = (worldX + tileSize/2) / tileSize;
gridY = (worldY + tileSize/2) / tileSize;
worldX = gridX * tileSize;
worldY = gridY * tileSize;
```

**Tunnel Wrapping:**
Khi entity ra khá»i cáº¡nh trÃ¡i/pháº£i báº£n Ä‘á»“, nÃ³ xuáº¥t hiá»‡n á»Ÿ phÃ­a Ä‘á»‘i diá»‡n:
```java
if (worldX + tileSize <= 0) worldX += mapWidth;
if (worldX >= mapWidth) worldX -= mapWidth;
```

### 5.3. CÃ i Ä‘áº·t Player (Player.java)

**Há»‡ thá»‘ng Ä‘iá»u khiá»ƒn:**
- Cháº¿ Ä‘á»™ 1P: Pacman sá»­ dá»¥ng cáº£ Arrow keys vÃ  WASD
- Cháº¿ Ä‘á»™ 2P: Pacman chá»‰ dÃ¹ng Arrow keys (WASD dÃ nh cho Ghost P2)
- Sá»­ dá»¥ng cÆ¡ cháº¿ `nextDirection`: ngÆ°á»i chÆ¡i nháº¥n hÆ°á»›ng má»›i, hÆ°á»›ng chá»‰ Ä‘á»•i khi Pacman Ä‘áº¿n giao lá»™ vÃ  hÆ°á»›ng Ä‘Ã³ há»£p lá»‡

**Hoáº¡t áº£nh miá»‡ng:**
Pacman cÃ³ animation má»Ÿ/Ä‘Ã³ng miá»‡ng liÃªn tá»¥c:
- `mouthAngle`: gÃ³c má»Ÿ miá»‡ng (2Â° â†’ 45Â°)
- Má»—i 3 frame: thay Ä‘á»•i 12Â° (má»Ÿ hoáº·c Ä‘Ã³ng)
- HÆ°á»›ng miá»‡ng xoay theo direction: right=0Â°, up=90Â°, left=180Â°, down=270Â°

**Hoáº¡t áº£nh cháº¿t:**
Khi bá»‹ Ghost Äƒn, Pacman thá»±c hiá»‡n animation "co láº¡i":
- `deathAngle` tÄƒng 4Â° má»—i frame (tá»•ng 90 frame)
- `arcAngle = 360 - deathAngle` â†’ Pacman thu nhá» dáº§n thÃ nh hÆ° khÃ´ng

**Rendering:**
Pacman Ä‘Æ°á»£c váº½ báº±ng Graphics2D thuáº§n (khÃ´ng dÃ¹ng sprite sheet):
- ThÃ¢n: `fillArc()` vá»›i mÃ u cam
- Tai mÃ¨o: 2 tam giÃ¡c (`fillPolygon()`) vá»›i pháº§n trong mÃ u há»“ng
- Máº¯t: 2 hÃ¬nh trÃ²n nhá» Ä‘en (`fillOval()`)

### 5.4. CÃ i Ä‘áº·t Ghost AI (Ghost.java vÃ  cÃ¡c lá»›p con)

#### 5.4.1. MÃ¡y tráº¡ng thÃ¡i Ghost

Ghost sá»­ dá»¥ng State Machine vá»›i 6 tráº¡ng thÃ¡i, má»—i tráº¡ng thÃ¡i cÃ³ logic update riÃªng:

**IN_HOUSE:** Ghost á»Ÿ trong nhÃ  ma, Ä‘áº¿m `releaseTimer`. Khi Ä‘áº¡t `releaseDelay`, chuyá»ƒn sang EXITING_HOUSE.
- Blinky: delay = 0 (ra ngay)
- Pinky: delay = 0
- Inky: delay = 180 frames (3 giÃ¢y)
- Clyde: delay = 360 frames (6 giÃ¢y)

**EXITING_HOUSE:** Ghost di chuyá»ƒn ra khá»i nhÃ  ma theo trÃ¬nh tá»±: sang ngang â†’ lÃªn trÃªn â†’ ra ngoÃ i. Khi Ä‘áº¿n Ã´ (13, 11), chuyá»ƒn sang SCATTER hoáº·c CHASE.

**SCATTER/CHASE:** Ghost di chuyá»ƒn theo AI, táº¡i giao lá»™ chá»n hÆ°á»›ng tá»‘i Æ°u theo Target Tile Algorithm. Tá»‘c Ä‘á»™ giáº£m trong tunnel (speed = 2).

**FRIGHTENED:** Di chuyá»ƒn ngáº«u nhiÃªn, tá»‘c Ä‘á»™ cháº­m (speed = 2). Khi `frightTimer < 120` frames â†’ nháº¥p nhÃ¡y tráº¯ng/xanh.

**EATEN:** Chá»‰ hiá»ƒn thá»‹ máº¯t, di chuyá»ƒn nhanh (speed = 6) vá» cá»­a nhÃ  ma (13, 11), sau Ä‘Ã³ dá»‹ch chuyá»ƒn vÃ o trong nhÃ  vÃ  chuyá»ƒn EXITING_HOUSE.

#### 5.4.2. Thuáº­t toÃ¡n chá»n hÆ°á»›ng

```java
chooseDirectionToTarget(targetX, targetY):
    reverse = getReverse(currentDirection)
    candidates = ["up", "left", "down", "right"]
    
    for each dir in candidates:
        if dir == reverse: skip    // KhÃ´ng quay Ä‘áº§u
        if !canMove(dir): skip     // KhÃ´ng Ä‘i vÃ o tÆ°á»ng
        
        nextCol = gridX + dx(dir)
        nextRow = gridY + dy(dir)
        dist = âˆš((nextCol-targetX)Â² + (nextRow-targetY)Â²)
        
        if dist < bestDist:
            bestDist = dist
            bestDir = dir
    
    direction = bestDir ?? reverse  // Dead-end: quay Ä‘áº§u
```

#### 5.4.3. Rendering Ghost

Ghost Ä‘Æ°á»£c váº½ báº±ng Graphics2D:
- ThÃ¢n trÃªn: hÃ¬nh bÃ¡n nguyá»‡t (`fillArc()`)
- ThÃ¢n dÆ°á»›i: hÃ¬nh chá»¯ nháº­t (`fillRect()`)
- ChÃ¢n sÃ³ng: 3 hÃ¬nh bÃ¡n nguyá»‡t nhá», Ä‘á»•i frame táº¡o hiá»‡u á»©ng nháº¥p nhÃ´
- Máº¯t: 2 hÃ¬nh oval tráº¯ng + Ä‘á»“ng tá»­ xanh, hÆ°á»›ng theo direction
- Frightened: body xanh dÆ°Æ¡ng, máº·t hoáº£ng sá»£ (miá»‡ng zÃ­c-záº¯c)
- Eaten: chá»‰ váº½ máº¯t

### 5.5. CÃ i Ä‘áº·t há»‡ thá»‘ng báº£n Ä‘á»“ (TileManager.java)

**Náº¡p báº£n Ä‘á»“ (`loadMap()`):**
Äá»c file text tá»« resources, parse ma tráº­n sá»‘ 28Ã—30 vÃ o máº£ng `mapTileNumber[col][row]`.

**Rendering báº£n Ä‘á»“ (`draw()`):**
- Má»—i map cÃ³ mÃ u tÆ°á»ng riÃªng (6 bá»™ mÃ u: Classic Blue, Forest Green, Desert Tan, Ice Blue, Volcano Red, Night Blue)
- TÆ°á»ng: váº½ khá»‘i mÃ u + highlight viá»n á»Ÿ cáº¡nh tiáº¿p giÃ¡p Ä‘Æ°á»ng Ä‘i
- Dot: cháº¥m trÃ²n 4px mÃ u há»“ng nháº¡t
- Power Pellet: cháº¥m trÃ²n 12px, nháº¥p nhÃ¡y (toggle má»—i 10 frame)
- Ghost Door: thanh ngang 4px mÃ u há»“ng

**Äáº¿m cháº¥m (`countDots()`):** Äáº¿m tá»•ng tile loáº¡i 2 vÃ  3, gÃ¡n cho `dotsRemaining` vÃ  `totalDots`. Khi `dotsRemaining = 0` â†’ Win.

### 5.6. CÃ i Ä‘áº·t xá»­ lÃ½ phÃ­m (KeyHandler.java)

**Kiáº¿n trÃºc phÃ¢n tÃ¡ch theo state:**
Má»—i game state cÃ³ phÆ°Æ¡ng thá»©c xá»­ lÃ½ input riÃªng:
- `titleInput()`: Äiá»u hÆ°á»›ng menu (W/S/â†‘/â†“ + Enter)
- `settingInput()`: Thay Ä‘á»•i cÃ i Ä‘áº·t (A/D/â†/â†’) + BACK/START
- `playInput()`: Di chuyá»ƒn P1 (Arrows) + P2 (WASD) + Pause (P/ESC)
- `pauseInput()`, `gameOverInput()`, `winInput()`: Chá»n tÃ¹y chá»n

**Toggle Ã¢m thanh toÃ n cá»¥c:**
- PhÃ­m K: Báº­t/táº¯t nháº¡c ná»n (Music)
- PhÃ­m L: Báº­t/táº¯t hiá»‡u á»©ng Ã¢m thanh (SFX)

### 5.7. CÃ i Ä‘áº·t há»‡ thá»‘ng Ã¢m thanh (Sound.java)

**Danh sÃ¡ch Ã¢m thanh:**

| Index | File | MÃ´ táº£ |
|-------|------|-------|
| 0 | BlueBoyAdventure.wav | Nháº¡c ná»n (loop) |
| 1 | coin.wav | Ä‚n cháº¥m |
| 2 | powerup.wav | Ä‚n Power Pellet |
| 3 | hitmonster.wav | Ä‚n Ghost |
| 4 | receivedamage.wav | Pacman cháº¿t |
| 5 | fanfare.wav | HoÃ n thÃ nh mÃ n |
| 6 | levelup.wav | Extra life |
| 7 | cursor.wav | Di chuyá»ƒn cursor menu |
| 8 | gameover.wav | Game Over |

**PhÃ¡t Ã¢m thanh song song:**
- Nháº¡c ná»n: dÃ¹ng `clip` chÃ­nh, phÃ¡t `loop(LOOP_CONTINUOUSLY)`
- Hiá»‡u á»©ng: dÃ¹ng `playSE()` táº¡o `Clip` má»›i má»—i láº§n, khÃ´ng áº£nh hÆ°á»Ÿng clip chÃ­nh

### 5.8. CÃ i Ä‘áº·t cháº¿ Ä‘á»™ 2 ngÆ°á»i chÆ¡i

**Khi báº­t 2P mode:**
- Player 1 (Pacman): Ä‘iá»u khiá»ƒn báº±ng Arrow keys
- Player 2 (Blinky): Ä‘iá»u khiá»ƒn báº±ng WASD
- `ghosts[0].isPlayerControlled = true`: táº¯t AI cho Blinky
- Blinky hiá»ƒn thá»‹ nhÃ£n "P2", Pacman hiá»ƒn thá»‹ "P1"
- Ghost P2 váº«n bá»‹ áº£nh hÆ°á»Ÿng bá»Ÿi Power Pellet (cháº­m láº¡i, Ä‘á»•i mÃ u)
- Khi táº¥t cáº£ máº¡ng háº¿t: hiá»ƒn thá»‹ "GHOST WINS!" thay vÃ¬ "GAME OVER"
- Khi Pacman Äƒn háº¿t dots: hiá»ƒn thá»‹ "CAT WINS!"
## CHÆ¯Æ NG 6: KIá»‚M THá»¬ VÃ€ ÄÃNH GIÃ

### 6.1. MÃ´i trÆ°á»ng kiá»ƒm thá»­

| ThÃ nh pháº§n | Chi tiáº¿t |
|-----------|---------|
| Há»‡ Ä‘iá»u hÃ nh | Windows 10/11 |
| JDK | Java SE 8+ |
| IDE | IntelliJ IDEA |
| RAM | 8 GB |
| CPU | Intel Core i5 trá»Ÿ lÃªn |

### 6.2. Ká»‹ch báº£n kiá»ƒm thá»­ chá»©c nÄƒng

#### 6.2.1. Kiá»ƒm thá»­ menu vÃ  Ä‘iá»u hÆ°á»›ng

| STT | Ká»‹ch báº£n | BÆ°á»›c thá»±c hiá»‡n | Káº¿t quáº£ mong Ä‘á»£i | Káº¿t quáº£ |
|-----|---------|---------------|-------------------|---------|
| 1 | Má»Ÿ game | Cháº¡y Main.java | Hiá»ƒn thá»‹ Title Screen | âœ… Äáº¡t |
| 2 | Di chuyá»ƒn menu | Nháº¥n â†‘/â†“ trÃªn Title | Highlight di chuyá»ƒn giá»¯a 3 nÃºt | âœ… Äáº¡t |
| 3 | VÃ o Settings | Chá»n START + Enter | Hiá»ƒn thá»‹ Setting Screen | âœ… Äáº¡t |
| 4 | Äá»•i mode 2P | Trong Settings, nháº¥n â†’ á»Ÿ hÃ ng Player | Chuyá»ƒn sang 2P | âœ… Äáº¡t |
| 5 | Chá»n Map | Nháº¥n â†/â†’ á»Ÿ hÃ ng Map | Map thay Ä‘á»•i 1-6 | âœ… Äáº¡t |
| 6 | Äá»•i Ä‘á»™ khÃ³ | Nháº¥n â†/â†’ á»Ÿ hÃ ng Difficulty | Äá»•i Easy/Normal/Hard | âœ… Äáº¡t |
| 7 | Quay láº¡i | Chá»n BACK hoáº·c ESC | Vá» Title Screen | âœ… Äáº¡t |
| 8 | Xem hÆ°á»›ng dáº«n | Chá»n HOW TO PLAY | Hiá»ƒn thá»‹ Instructions | âœ… Äáº¡t |
| 9 | ThoÃ¡t game | Chá»n EXIT | ÄÃ³ng á»©ng dá»¥ng | âœ… Äáº¡t |

#### 6.2.2. Kiá»ƒm thá»­ gameplay

| STT | Ká»‹ch báº£n | BÆ°á»›c thá»±c hiá»‡n | Káº¿t quáº£ mong Ä‘á»£i | Káº¿t quáº£ |
|-----|---------|---------------|-------------------|---------|
| 1 | Báº¯t Ä‘áº§u game | START tá»« Settings | Hiá»‡n "READY!" 2s rá»“i chÆ¡i | âœ… Äáº¡t |
| 2 | Di chuyá»ƒn Pacman | Nháº¥n Arrow keys | Pacman di chuyá»ƒn Ä‘Ãºng hÆ°á»›ng | âœ… Äáº¡t |
| 3 | Va cháº¡m tÆ°á»ng | Di chuyá»ƒn vÃ o tÆ°á»ng | Pacman dá»«ng láº¡i | âœ… Äáº¡t |
| 4 | Ä‚n dot | Äi qua Ã´ cÃ³ dot | Dot biáº¿n máº¥t, +10 Ä‘iá»ƒm | âœ… Äáº¡t |
| 5 | Ä‚n Power Pellet | Äi qua Ã´ cÃ³ pellet | Ghost Ä‘á»•i xanh, +50 Ä‘iá»ƒm | âœ… Äáº¡t |
| 6 | Ä‚n Ghost | Cháº¡m Ghost khi Frightened | Ghost thÃ nh máº¯t, +200/400/... | âœ… Äáº¡t |
| 7 | Bá»‹ Ghost Äƒn | Cháº¡m Ghost bÃ¬nh thÆ°á»ng | Máº¥t 1 máº¡ng, death animation | âœ… Äáº¡t |
| 8 | Game Over | Máº¥t háº¿t 3 máº¡ng | Hiá»‡n mÃ n hÃ¬nh Game Over | âœ… Äáº¡t |
| 9 | Tháº¯ng mÃ n | Ä‚n háº¿t táº¥t cáº£ dots | Hiá»‡n "LEVEL COMPLETE!" | âœ… Äáº¡t |
| 10 | Tunnel wrap | Äi ra cáº¡nh trÃ¡i/pháº£i | Xuáº¥t hiá»‡n phÃ­a Ä‘á»‘i diá»‡n | âœ… Äáº¡t |
| 11 | Pause | Nháº¥n P hoáº·c ESC | Hiá»‡n menu Pause | âœ… Äáº¡t |
| 12 | Toggle Music | Nháº¥n K | Báº­t/táº¯t nháº¡c ná»n | âœ… Äáº¡t |
| 13 | Toggle SFX | Nháº¥n L | Báº­t/táº¯t hiá»‡u á»©ng Ã¢m thanh | âœ… Äáº¡t |

#### 6.2.3. Kiá»ƒm thá»­ Ghost AI

| STT | Ká»‹ch báº£n | MÃ´ táº£ | Káº¿t quáº£ |
|-----|---------|-------|---------|
| 1 | Blinky chase | Blinky di chuyá»ƒn vá» phÃ­a Pacman | âœ… Äáº¡t |
| 2 | Pinky ambush | Pinky nháº¯m 4 Ã´ trÆ°á»›c Pacman | âœ… Äáº¡t |
| 3 | Inky flanking | Inky sá»­ dá»¥ng vá»‹ trÃ­ Blinky Ä‘á»ƒ tÃ­nh target | âœ… Äáº¡t |
| 4 | Clyde retreat | Clyde rÃºt lui khi gáº§n Pacman (<8 Ã´) | âœ… Äáº¡t |
| 5 | Mode cycling | Ghost chuyá»ƒn Scatter â†” Chase theo timer | âœ… Äáº¡t |
| 6 | Frightened random | Ghost di chuyá»ƒn ngáº«u nhiÃªn khi Frightened | âœ… Äáº¡t |
| 7 | Eaten return | Ghost bá»‹ Äƒn quay vá» nhÃ  ma | âœ… Äáº¡t |
| 8 | Release timing | Ghost ra nhÃ  theo thá»© tá»± Ä‘Ãºng delay | âœ… Äáº¡t |
| 9 | No reverse | Ghost khÃ´ng tá»± quay Ä‘áº§u táº¡i giao lá»™ | âœ… Äáº¡t |
| 10 | Tunnel slowdown | Ghost cháº­m láº¡i trong tunnel | âœ… Äáº¡t |

#### 6.2.4. Kiá»ƒm thá»­ cháº¿ Ä‘á»™ 2 ngÆ°á»i chÆ¡i

| STT | Ká»‹ch báº£n | Káº¿t quáº£ |
|-----|---------|---------|
| 1 | P1 dÃ¹ng Arrows, P2 dÃ¹ng WASD | âœ… Äáº¡t |
| 2 | P2 Ghost khÃ´ng cháº¡y AI | âœ… Äáº¡t |
| 3 | NhÃ£n P1/P2 hiá»ƒn thá»‹ Ä‘Ãºng | âœ… Äáº¡t |
| 4 | Ghost P2 bá»‹ áº£nh hÆ°á»Ÿng Power Pellet | âœ… Äáº¡t |
| 5 | Game Over hiá»‡n "GHOST WINS!" | âœ… Äáº¡t |
| 6 | Win hiá»‡n "CAT WINS!" | âœ… Äáº¡t |

### 6.3. Kiá»ƒm thá»­ hiá»‡u nÄƒng

| Chá»‰ sá»‘ | Káº¿t quáº£ |
|--------|---------|
| FPS á»•n Ä‘á»‹nh | 60 FPS (khÃ´ng drop frame) |
| Thá»i gian khá»Ÿi Ä‘á»™ng | < 2 giÃ¢y |
| RAM sá»­ dá»¥ng | ~50-80 MB |
| CPU sá»­ dá»¥ng | < 5% (idle), < 15% (playing) |

### 6.4. ÄÃ¡nh giÃ¡ tá»•ng thá»ƒ

**Æ¯u Ä‘iá»ƒm:**
1. Kiáº¿n trÃºc OOP rÃµ rÃ ng, dá»… má»Ÿ rá»™ng vÃ  báº£o trÃ¬.
2. Ghost AI mÃ´ phá»ng trung thá»±c hÃ nh vi trong game gá»‘c vá»›i 4 chiáº¿n thuáº­t khÃ¡c nhau.
3. Há»‡ thá»‘ng tráº¡ng thÃ¡i game hoÃ n chá»‰nh, chuyá»ƒn Ä‘á»•i mÆ°á»£t mÃ .
4. Giao diá»‡n UI hiá»‡n Ä‘áº¡i vá»›i gradient, bo trÃ²n, hiá»‡u á»©ng hover.
5. Há»— trá»£ 6 báº£n Ä‘á»“ vá»›i há»‡ thá»‘ng mÃ u sáº¯c riÃªng biá»‡t.
6. Cháº¿ Ä‘á»™ 2 ngÆ°á»i chÆ¡i sÃ¡ng táº¡o vÃ  hoáº¡t Ä‘á»™ng á»•n Ä‘á»‹nh.
7. Há»‡ thá»‘ng Ã¢m thanh Ä‘áº§y Ä‘á»§ vá»›i toggle báº­t/táº¯t.
8. Hiá»‡u nÄƒng tá»‘t, FPS á»•n Ä‘á»‹nh 60.

**Háº¡n cháº¿:**
1. Äá»“ há»a sá»­ dá»¥ng Graphics2D váº½ trá»±c tiáº¿p, chÆ°a tÃ­ch há»£p sprite sheet chuyÃªn nghiá»‡p.
2. ChÆ°a cÃ³ há»‡ thá»‘ng lÆ°u Ä‘iá»ƒm cao (High Score).
3. ChÆ°a cÃ³ hiá»‡u á»©ng particle vÃ  transition animation giá»¯a cÃ¡c mÃ n hÃ¬nh.
4. ChÆ°a há»— trá»£ gamepad/controller.
5. Ã‚m thanh sá»­ dá»¥ng file WAV chiáº¿m dung lÆ°á»£ng lá»›n.

---

## CHÆ¯Æ NG 7: Káº¾T LUáº¬N VÃ€ HÆ¯á»šNG PHÃT TRIá»‚N

### 7.1. Káº¿t luáº­n

Äá»“ Ã¡n Ä‘Ã£ hoÃ n thÃ nh má»¥c tiÃªu xÃ¢y dá»±ng game Pacman 2D hoÃ n chá»‰nh báº±ng ngÃ´n ngá»¯ Java, Ä‘Ã¡p á»©ng Ä‘áº§y Ä‘á»§ cÃ¡c yÃªu cáº§u Ä‘á» ra:

1. **Kiáº¿n trÃºc há»‡ thá»‘ng:** Thiáº¿t káº¿ theo mÃ´ hÃ¬nh OOP vá»›i 15 file Java (~2,500 dÃ²ng mÃ£), phÃ¢n chia rÃµ rÃ ng thÃ nh 4 package chá»©c nÄƒng (main, entity, ghost, tile).

2. **Há»‡ thá»‘ng báº£n Ä‘á»“:** CÃ i Ä‘áº·t thÃ nh cÃ´ng tile-based map system há»— trá»£ 6 báº£n Ä‘á»“ khÃ¡c nhau, má»—i báº£n Ä‘á»“ cÃ³ theme mÃ u sáº¯c riÃªng.

3. **Ghost AI:** Láº­p trÃ¬nh 4 chiáº¿n thuáº­t AI riÃªng biá»‡t cho 4 Ghost (Blinky, Pinky, Inky, Clyde), mÃ´ phá»ng trung thá»±c hÃ nh vi trong game Pacman gá»‘c 1980.

4. **Há»‡ thá»‘ng tráº¡ng thÃ¡i:** CÃ i Ä‘áº·t Ä‘áº§y Ä‘á»§ 7 tráº¡ng thÃ¡i game (Title, Setting, Ready, Play, Pause, GameOver, Win) vá»›i chuyá»ƒn Ä‘á»•i mÆ°á»£t mÃ .

5. **Cháº¿ Ä‘á»™ 2P:** PhÃ¡t triá»ƒn thÃ nh cÃ´ng cháº¿ Ä‘á»™ Ä‘á»‘i khÃ¡ng 2 ngÆ°á»i chÆ¡i, cho phÃ©p P2 Ä‘iá»u khiá»ƒn Ghost Blinky.

6. **Giao diá»‡n vÃ  Ã¢m thanh:** Thiáº¿t káº¿ UI hiá»‡n Ä‘áº¡i vÃ  tÃ­ch há»£p há»‡ thá»‘ng Ã¢m thanh hoÃ n chá»‰nh.

Qua quÃ¡ trÃ¬nh thá»±c hiá»‡n Ä‘á»“ Ã¡n, nhÃ³m Ä‘Ã£ tÃ­ch lÅ©y Ä‘Æ°á»£c nhiá»u kinh nghiá»‡m quÃ½ bÃ¡u vá» láº­p trÃ¬nh hÆ°á»›ng Ä‘á»‘i tÆ°á»£ng, thiáº¿t káº¿ game 2D, cÃ i Ä‘áº·t AI cho NPC, vÃ  quáº£n lÃ½ dá»± Ã¡n pháº§n má»m.

### 7.2. HÆ°á»›ng phÃ¡t triá»ƒn

1. **Sprite Sheet & Animation:** Thay tháº¿ Ä‘á»“ há»a Graphics2D báº±ng sprite sheet chuyÃªn nghiá»‡p, thÃªm animation mÆ°á»£t mÃ  cho táº¥t cáº£ entity.

2. **High Score System:** LÆ°u Ä‘iá»ƒm cao vÃ o file/database, hiá»ƒn thá»‹ báº£ng xáº¿p háº¡ng.

3. **ThÃªm báº£n Ä‘á»“:** PhÃ¡t triá»ƒn map editor cho phÃ©p ngÆ°á»i chÆ¡i tá»± táº¡o báº£n Ä‘á»“.

4. **Networking/Online:** CÃ i Ä‘áº·t cháº¿ Ä‘á»™ chÆ¡i 2 ngÆ°á»i qua máº¡ng (LAN/Internet) sá»­ dá»¥ng Java Socket.

5. **Power-ups má»Ÿ rá»™ng:** ThÃªm cÃ¡c item Ä‘áº·c biá»‡t (tÄƒng tá»‘c, Ä‘Ã³ng bÄƒng ghost, thÃªm máº¡ng).

6. **AI nÃ¢ng cao:** Ãp dá»¥ng thuáº­t toÃ¡n A* pathfinding thay cho Target Tile, hoáº·c machine learning cho Ghost thÃ­ch á»©ng.

7. **Cross-platform:** Chuyá»ƒn Ä‘á»•i sang framework LibGDX hoáº·c JavaFX Ä‘á»ƒ há»— trá»£ mobile (Android).

8. **Hiá»‡u á»©ng Ä‘á»“ há»a:** ThÃªm particle effects, screen shake, transition animations.

---

## TÃ€I LIá»†U THAM KHáº¢O

[1] Toru Iwatani, "Pac-Man's creator reflects on 30 years of dot-munching", Wired, 2010.

[2] Jamey Pittman, "The Pac-Man Dossier", 2009. Available: https://www.gamedeveloper.com/design/the-pac-man-dossier

[3] Herbert Schildt, "Java: The Complete Reference", 12th Edition, McGraw-Hill Education, 2021.

[4] Oracle Documentation, "Java SE Documentation - Graphics2D", Oracle Corporation. Available: https://docs.oracle.com/javase/8/docs/api/java/awt/Graphics2D.html

[5] Oracle Documentation, "Java Sound API - Clip", Oracle Corporation. Available: https://docs.oracle.com/javase/8/docs/api/javax/sound/sampled/Clip.html

[6] Robert Nystrom, "Game Programming Patterns", Genever Benning, 2014.

[7] RyiSnow, "How to Make a 2D Game in Java", YouTube Tutorial Series, 2022.

[8] UC Berkeley, "CS 188 - Introduction to Artificial Intelligence: Pacman Projects", University of California, Berkeley.

[9] Joshua Bloch, "Effective Java", 3rd Edition, Addison-Wesley, 2018.

[10] Jesse Schell, "The Art of Game Design: A Book of Lenses", 3rd Edition, CRC Press, 2019.

---

## PHá»¤ Lá»¤C

### Phá»¥ lá»¥c A: Cáº¥u trÃºc file báº£n Ä‘á»“

Má»—i file báº£n Ä‘á»“ lÃ  ma tráº­n 28 cá»™t Ã— 30 hÃ ng, cÃ¡c giÃ¡ trá»‹ cÃ¡ch nhau báº±ng khoáº£ng tráº¯ng:
- 0: Outside (vÃ¹ng ngoÃ i)
- 1: Wall (tÆ°á»ng)
- 2: Dot (cháº¥m nhá» - 10 Ä‘iá»ƒm)
- 3: Power Pellet (viÃªn nÄƒng lÆ°á»£ng - 50 Ä‘iá»ƒm)
- 4: Ghost House (nhÃ  ma)
- 5: Empty Path (Ä‘Æ°á»ng trá»‘ng)
- 6: Ghost Door (cá»­a nhÃ  ma)

### Phá»¥ lá»¥c B: PhÃ­m táº¯t Ä‘iá»u khiá»ƒn

| PhÃ­m | Chá»©c nÄƒng |
|------|----------|
| â†‘ â†“ â† â†’ | Di chuyá»ƒn Pacman (P1) |
| W A S D | Di chuyá»ƒn Ghost (P2) / Pacman (1P) |
| P / ESC | Táº¡m dá»«ng game |
| Enter | XÃ¡c nháº­n lá»±a chá»n |
| K | Báº­t/táº¯t nháº¡c ná»n |
| L | Báº­t/táº¯t hiá»‡u á»©ng Ã¢m thanh |

### Phá»¥ lá»¥c C: Báº£ng thá»‘ng kÃª mÃ£ nguá»“n

| Package | Sá»‘ file | Sá»‘ dÃ²ng | MÃ´ táº£ |
|---------|---------|---------|-------|
| main | 6 | ~1,350 | Engine, UI, Input, Sound, Collision |
| entity | 2 | ~296 | Entity base, Player |
| ghost | 5 | ~520 | Ghost base, 4 Ghost con |
| tile | 2 | ~244 | Tile, TileManager |
| **Tá»•ng** | **15** | **~2,410** | |
