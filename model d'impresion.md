## model d'impresion 🖨️

**model d'impression 3 d du chassi**
se model est a metre dans open scad a telechargé dans se lien

[https://openscad.org/downloads.html](https://openscad.org/downloads.html)

[https://www.devtoolsdaily.com/openscad/playground/](https://www.devtoolsdaily.com/openscad/playground/)
**OPENSCAD**   ou   **openscad playground**

## a ne pas utilisé dehors sous la pluie ou dans l'eau system non etanche

```openscad
// ============================================================================
// CYBERDECK / MINI-PC "LUCAS PC" - BOITIER COMPLET PARAMETRIQUE
// ============================================================================
part = "all"; // "all", "base", "lid", "back_cover", "pin"

$fn = 48;

// --- PARAMETRES GENERAUX ---
wall = 2.5;
tol = 0.4; // Jeu mécanique pour emboîtement

// Dimensions globales (dictées par le clavier 285mm + marge)
total_w = 295;
total_d = 185; // Profondeur totale (clavier 122mm + zone arrière)
base_h = 46;   // Hauteur totale : 25.5mm sous le clavier + 20.5mm pour le clavier
lid_h = 18;    // Épaisseur capot écran

// --- DIMENSIONS DES COMPOSANTS ---
// 1. Clavier officiel Raspberry Pi (284.8 x 121.6 x 20.3 mm)
kb_w = 285 + tol;
kb_d = 122 + tol;
kb_h = 20.5;

// 2. Raspberry Pi 4B (85 x 56 mm, entraxes M2.5 : 58 x 49 mm)
rpi_w = 85;
rpi_d = 56;

// 3. Haut-parleur 3W (44 x 31 x 15 mm) & Ampli PAM8403 (23 x 18 mm)
spk_w = 44 + tol;
spk_d = 31 + tol;
amp_w = 24 + tol;
amp_d = 19 + tol;

// 4. SSD Lexar SL300 (101 x 50 x 11 mm)
ssd_w = 101 + tol;
ssd_d = 50 + tol;

// 5. Batterie Anker PowerCore 10000 (152.3 x 71.6 x 15.6 mm)
bat_w = 152.5 + tol;
bat_d = 72 + tol;

// 6. Ecran Elecrow 5" (121 x 78 mm, zone active 110 x 66 mm)
scr_pcb_w = 121.5 + tol;
scr_pcb_d = 78.5 + tol;
scr_view_w = 110;
scr_view_d = 66;

// 7. Charnière (3 en bas, 2 en haut)
hinge_r_out = 6.5;
hinge_r_in = 3.2; // Tunnel pour bâton de 6mm de diamètre
hinge_len = 28;
hinge_z = base_h; // Axe de rotation au sommet de la base

// ============================================================================
// ASSEMBLAGE / DISPOSITION SUR PLATEAU
// ============================================================================
if (part == "all") {
    base();
    translate([0, total_d + 25, 0]) lid();
    translate([total_w + 20, 0, 0]) screen_back_cover();
    translate([total_w + 20, 140, 0]) hinge_pin();
} else if (part == "base") {
    base();
} else if (part == "lid") {
    lid();
} else if (part == "back_cover") {
    screen_back_cover();
} else if (part == "pin") {
    hinge_pin();
}

// ============================================================================
// MODULES UTILITAIRES
// ============================================================================
module rounded_box(w, d, h, r=4) {
    hull() {
        for (x = [r, w - r], y = [r, d - r])
            translate([x, y, 0]) cylinder(r=r, h=h);
    }
}

module vent_grid(w, d, h, step=5, hole_r=1.5) {
    cols = floor(w / step);
    rows = floor(d / step);
    start_x = (w - (cols - 1) * step) / 2;
    start_y = (d - (rows - 1) * step) / 2;
    for (i = [0 : cols - 1], j = [0 : rows - 1]) {
        translate([start_x + i * step, start_y + j * step, -0.5])
            cylinder(r=hole_r, h=h + 1);
    }
}

module screw_boss(h, r_out=3.5, r_in=1.3) {
    difference() {
        cylinder(r=r_out, h=h);
        translate([0, 0, -0.5]) cylinder(r=r_in, h=h + 1);
    }
}

// ============================================================================
// 1. PARTIE BASSE (CLAVIER POSÉ SUR LES 3 COMPARTIMENTS)
// ============================================================================
module base() {
    comp_h = base_h - kb_h; // 25.5 mm sous le clavier
    inner_d = total_d - 2 * wall;

    c1_x = wall;
    c1_w = 115;

    c2_x = c1_x + c1_w + wall;
    c2_w = 75;

    c3_x = c2_x + c2_w + wall;
    c3_w = total_w - wall - c3_x;

    difference() {
        union() {
            rounded_box(total_w, total_d, base_h, r=4);

            // Charnière BAS : 3 cylindres creux sur le bord arrière (Y = total_d)
            for (i = [0, 2, 4]) {
                hx = (total_w / 2) - (2.5 * hinge_len) + i * hinge_len;
                translate([hx, total_d + hinge_r_out - 1, hinge_z])
                    rotate([0, 90, 0])
                    cylinder(r=hinge_r_out, h=hinge_len - tol);
            }
        }

        // --- ENCASTREMENT DU CLAVIER EN HAUT À L'AVANT (Y = 0) ---
        translate([(total_w - kb_w)/2, wall, comp_h])
            cube([kb_w, kb_d, kb_h + 1]);

        // --- ZONE ARRIERE HAUTE OUVERTE (sans barre transversale) ---
        translate([wall, wall + kb_d - 0.1, comp_h])
            cube([total_w - 2*wall, total_d - kb_d - 2*wall + 0.1, kb_h + 1]);

        // --- LES 3 COMPARTIMENTS ---
        translate([c1_x, wall, wall])
            cube([c1_w, inner_d, comp_h - wall + 0.1]);
        translate([c2_x, wall, wall])
            cube([c2_w, inner_d, comp_h - wall + 0.1]);
        translate([c3_x, wall, wall])
            cube([c3_w, inner_d, comp_h - wall + 0.1]);

        // --- GRILLE D'AERATION SOUS LE RASPBERRY PI ---
        translate([c1_x + 48, wall + 12, 0])
            vent_grid(52, 75, wall, step=6, hole_r=1.8);

        // --- GRILLE DE SON SUR LA PAROI LATERALE GAUCHE ---
        translate([0, wall + 16, wall + 3])
            rotate([0, 90, 0])
            translate([-(comp_h - wall - 5), 0, 0])
            vent_grid(comp_h - wall - 6, 42, wall, step=4.5, hole_r=1.3);

        // --- TROUS DES PORTS SUR LA FACE AVANT ---
        translate([c1_x + 48, -1, wall + 3])
            cube([32, wall + 2, 16]);
        translate([c1_x + 82, -1, wall + 3])
            cube([17, wall + 2, 14]);
        translate([-1, wall + 95, wall + 3])
            cube([wall + 2, 55, 12]);

        translate([c2_x + (c2_w - 15)/2, -1, wall + 4])
            cube([15, wall + 2, 8]);
        translate([c3_x + (c3_w - 15)/2, -1, wall + 4])
            cube([15, wall + 2, 8]);

        // --- TUNNELS DE PASSAGE DE CABLES ---
        translate([c1_x + 55, total_d - wall - 1, comp_h - 6])
            cube([18, wall + 2, 10]);
        translate([c2_x - wall - 1, total_d - 35, wall + 2])
            cube([wall + 2, 20, 12]);
        translate([c3_x - wall - 1, total_d - 35, wall + 2])
            cube([wall + 2, 20, 12]);

        // Tunnel traversant dans les 3 charnons du bas
        translate([0, total_d + hinge_r_out - 1, hinge_z])
            rotate([0, 90, 0])
            cylinder(r=hinge_r_in, h=total_w);
    }

    // --- ENTRETOISES DE FIXATION (VIS) POUR LE RASPBERRY PI 4 ---
    rpi_ox = c1_x + 47;
    rpi_oy = wall + 16;
    for (dx = [0, 49], dy = [0, 58]) {
        translate([rpi_ox + dx, rpi_oy + dy, wall])
            screw_boss(h=4, r_out=3.2, r_in=1.1);
    }

    // --- SOUS-COMPARTIMENT AUDIO ---
    sub_x = c1_x;
    sub_y = wall + 12;
    sub_h = comp_h - wall;
    difference() {
        translate([sub_x, sub_y, wall])
            cube([42, 80, sub_h]);
        translate([sub_x - 0.1, sub_y + 2, wall - 0.1])
            cube([38, 46, sub_h + 1]);
        translate([sub_x + 2, sub_y + 50, wall - 0.1])
            cube([36, 28, sub_h + 1]);
        translate([sub_x + 39, sub_y + 55, wall + 2])
            cube([5, 15, 10]);
        translate([sub_x + 12, sub_y + 47, wall + 2])
            cube([12, 5, 10]);
    }
}

// ============================================================================
// 2. PARTIE HAUTE (CAPOT RETOURNE, CHARNIERES HAUT CONSERVEES EN PLACE)
// ============================================================================
module lid() {
    scr_x = (total_w - scr_pcb_w) / 2;
    scr_y = (total_d - scr_pcb_d) / 2;

    cover_w = scr_pcb_w + 30;
    cover_d = scr_pcb_d + 24;
    cx = scr_x - 15;
    cy = scr_y - 12;
    cover_h = 3;

    union() {
        // Corps du capot retourné sur Z (plots de vis et logement côté dos)
        translate([0, 0, lid_h])
            mirror([0, 0, 1])
            union() {
                difference() {
                    rounded_box(total_w, total_d, lid_h, r=4);

                    // 1. Fenêtre AVANT de l'écran
                    translate([(total_w - scr_view_w)/2, (total_d - scr_view_d)/2, -0.5])
                        cube([scr_view_w, scr_view_d, wall + 1]);

                    // 2. Logement encastré pour le PCB de l'écran
                    translate([scr_x, scr_y, wall])
                        cube([scr_pcb_w, scr_pcb_d, lid_h]);

                    // 3. Logement ARRIERE pour le cache "LUCAS PC"
                    translate([cx, cy, wall + 5])
                        cube([cover_w, cover_d, lid_h]);

                    // 4. Trou de passage de câble Écran <-> RPi
                    translate([c1_x_ref(), -1, wall + 5])
                        cube([18, cy + 2, 8]);
                }

                // 4 plots à vis M3 (désormais côté dos après miroir)
                for (dx = [5, cover_w - 5], dy = [5, cover_d - 5]) {
                    translate([cx + dx, cy + dy, wall])
                        screw_boss(h=lid_h - wall - cover_h, r_out=4, r_in=1.3);
                }
            }

        // Charnière HAUT : 2 cylindres conservés à leur position d'origine
        difference() {
            for (i = [1, 3]) {
                hx = (total_w / 2) - (2.5 * hinge_len) + i * hinge_len;
                translate([hx, -hinge_r_out + 1, hinge_r_out])
                    rotate([0, 90, 0])
                    cylinder(r=hinge_r_out, h=hinge_len - tol);
            }

            // Tunnel traversant dans les 2 charnons du haut
            translate([0, -hinge_r_out + 1, hinge_r_out])
                rotate([0, 90, 0])
                cylinder(r=hinge_r_in, h=total_w);
        }
    }
}
function c1_x_ref() = wall + 55;

// ============================================================================
// 3. CACHE ARRIERE DE L'ECRAN
// ============================================================================
module screen_back_cover() {
    cover_w = scr_pcb_w + 30 - tol;
    cover_d = scr_pcb_d + 24 - tol;
    cover_h = 3;
    difference() {
        union() {
            rounded_box(cover_w, cover_d, cover_h, r=3);
            translate([cover_w/2, cover_d/2, cover_h])
            difference() {
                translate([-48, -13, 0]) rounded_box(96, 26, 1.4, r=4);
                translate([-45.5, -10.5, -0.5]) rounded_box(91, 21, 2.5, r=2.5);
            }
            translate([cover_w/2, cover_d/2, cover_h])
            linear_extrude(height=1.4)
            text("LUCAS PC", size=11, font="Liberation Sans:style=Bold", halign="center", valign="center");
        }
        for (dx = [5, cover_w - 5], dy = [5, cover_d - 5]) {
            translate([dx, dy, -0.5])
                cylinder(r=1.7, h=cover_h + 1);
            translate([dx, dy, cover_h - 1.2])
                cylinder(r1=1.7, r2=3.2, h=1.3);
        }
        translate([25, -0.5, -0.5])
            cube([18, 10, cover_h + 1]);
    }
}

// ============================================================================
// 4. BATON (GOUPILLE DE CHARNIERE)
// ============================================================================
module hinge_pin() {
    pin_len = (5 * hinge_len) + 12;
    pin_r = hinge_r_in - 0.35;
    union() {
        translate([0, pin_r, pin_r])
            rotate([0, 90, 0])
            cylinder(r=pin_r, h=pin_len);
        translate([0, pin_r, pin_r])
            rotate([0, 90, 0])
            cylinder(r=hinge_r_out, h=5);
    }
}

