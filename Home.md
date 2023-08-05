table(entry_dt_0[entry_dt_0$crops %in% c("Corn", "Soybeans"),]$ea_isdeactivated)


temp_merge_trait <- merge(entry_dt_trait_0, trait_dt, by.x=c("crops","questioncode"), by.y=c("crop","questioncode"))
table(temp_merge_trait$crops)

temp_merge_unit <- merge(temp_merge_trait, unit_dt, by.x=c("region","crops","uomcode"), by.y=c("region","crop","unit_old"))
table(temp_merge_unit$crops)


unique(temp_merge_trait[, .(region, crops, uomcode)])

region      crops   uomcode
 1:     NA       Corn       PCT
 2:     NA       Corn KG_PER_HL
 3:     NA     Cotton       PCT
 4:     NA     Cotton KG_PER_HA
 5:     NA OSR-Canola    Q_HA_0
 6:     NA OSR-Canola       PCT
 7:     NA OSR-Canola KG_PER_HL
 8:     NA OSR-Canola LB_PER_BU
 9:     NA      Wheat    Q_HA_0
10:     NA      Wheat       PCT
11:     NA      Wheat KG_PER_HL


unique(unit_dt[, .(region, crop, unit_old)])

 region       crop             unit_old
 1:     NA       Corn              Percent
 2:     NA       Corn     Quintals/Hectare
 3:     NA       Corn Kilograms/Hectoliter
 4:     NA   Soybeans              Percent
 5:     NA   Soybeans     Quintals/Hectare
 6:     NA      Wheat              Percent
 7:     NA      Wheat         Tons/Hectare
 8:     NA OSR-Canola         Tons/Hectare
 9:     NA     Cotton    Kilograms/Hectare
10:     NA     Cotton            KG_PER_HA
11:     NA     Cotton              Percent
12:     NA     Cotton                  PCT
13:     AF       Corn              Percent
14: Africa       Corn                  PCT
15:     AF       Corn     Quintals/Hectare
16: Africa       Corn               Q_HA_0
17:     AF       Corn Kilograms/Hectoliter
18: Africa       Corn            KG_PER_HL
19:     AF   Soybeans              Percent
20:     AF   Soybeans     Quintals/Hectare
21:     AF      Wheat              Percent
22:     AF      Wheat         Tons/Hectare
23:     AF OSR-Canola         Tons/Hectare
24:     AP       Corn              Percent
25:     AP       Corn     Quintals/Hectare
26:     AP       Corn Kilograms/Hectoliter
27:     AP   Soybeans              Percent
28:     AP   Soybeans     Quintals/Hectare
29:     AP      Wheat              Percent
30:     AP      Wheat         Tons/Hectare
31:     AP OSR-Canola         Tons/Hectare
32:     EU       Corn              Percent
33:     EU       Corn     Quintals/Hectare
34:     EU       Corn Kilograms/Hectoliter
35:     EU   Soybeans              Percent
36:     EU   Soybeans     Quintals/Hectare
37:     EU      Wheat              Percent
38:     EU      Wheat         Tons/Hectare
39:     EU OSR-Canola         Tons/Hectare
40:     LA       Corn              Percent
41:     LA       Corn     Quintals/Hectare
42:     LA       Corn Kilograms/Hectoliter
43:     LA   Soybeans              Percent
44:     LA   Soybeans     Quintals/Hectare
45:     LA      Wheat              Percent
46:     LA      Wheat         Tons/Hectare
47:     LA OSR-Canola         Tons/Hectare
48:     NA      Wheat               Q_HA_0
49:     NA      Wheat                  PCT
50:     NA      Wheat            KG_PER_HL
51:     NA OSR-Canola               Q_HA_0
52:     NA OSR-Canola                  PCT
53:     NA OSR-Canola            KG_PER_HL
    region       crop             unit_old


