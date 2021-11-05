### CRIANDO FS VERITAS - MAQUINAS VMWARE

* **RECONHECER OS DISCOS NO SERVIDOR:**
<pre><code>root@snelnx397 # find /sys -type f -name scan | grep host | while read valor; do echo "- - -" >  $valor; done
root@snelnx397 # fdisk -l > /var/tmp/newdisks
root@snelnx397 # cat /proc/partitions > /var/tmp/newpartitions
root@snelnx397 # diff /var/tmp/olddisks /var/tmp/newdisks</code></pre>

* **RECONHECENDO OS DISCOS PARA O VERITAS:**
<pre><code>root@snelnx397 # vxdisk scandisks</code></pre>

* **LISTANDO OS DISCOS:**
<pre><code>root@snelnx397 # vxdisk -eo alldgs list
DEVICE       TYPE           DISK        GROUP        STATUS               OS_NATIVE_NAME   ATTR
sda          auto:none      -            -           online invalid       sda              -
sdb          auto:none      -            -           online invalid       sdb              -
sdc          auto:none      -            -           online invalid       sdc              -
sdd          auto           -            -           error                sdd              -
sde          auto           -            -           error                sde              -
sdf          auto           -            -           error                sdf              -
sdg          auto           -            -           error                sdg              -
sdh          auto           -            -           error                sdh              -
sdi          auto           -            -           error                sdi              -
sdj          auto           -            -           error                sdj              -
sdk          auto           -            -           error                sdk              -
sdl          auto           -            -           error                sdl              -
sdm          auto           -            -           error                sdm              -
sdn          auto           -            -           error                sdn              -
sdo          auto           -            -           error                sdo              -
sdp          auto           -            -           error                sdp              -</code></pre>

* **VERIFICAR SE ALGUM DOS DISCOS ACIMA ESTÃO SENDO UTILIZADOS PELO PV:**
<pre><code>root@snelnx397 # pvs
  PV         VG           Fmt  Attr PSize   PFree
  /dev/sdb1  vg_ora11gCL  lvm2 a-     9.27g    0
  /dev/sdc1  snelnx397_vg lvm2 a-   104.00g    0</code></pre>

* **FDISK PARA O VERITAS:**
<pre><code>root@snelnx397 # vxdisksetup -i sdd
-bash: vxdisksetup: command not found</code></pre>

#### CASO COMANDO ACIMA NÃO SEJA ENCONTRADO, EXECUTAR COMANDO ABAIXO:

<pre><code>root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdd
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sde
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdf
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdg
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdh
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdi
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdj
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdk
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdl
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdm
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdn
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdo
root@snelnx397 # /etc/vx/bin/vxdisksetup -i sdp</code></pre>

* **VALIDAR SE OS DISCOS ESTÃO ONLINE:**
<pre><code>root@snelnx397 # vxdisk -eo alldgs list
DEVICE       TYPE           DISK        GROUP        STATUS               OS_NATIVE_NAME   ATTR
sda          auto:none      -            -           online invalid       sda              -
sdb          auto:none      -            -           online invalid       sdb              -
sdc          auto:none      -            -           online invalid       sdc              -
sdd          auto:cdsdisk   -            -           online               sdd              -
sde          auto:cdsdisk   -            -           online               sde              -
sdf          auto:cdsdisk   -            -           online               sdf              -
sdg          auto:cdsdisk   -            -           online               sdg              -
sdh          auto:cdsdisk   -            -           online               sdh              -
sdi          auto:cdsdisk   -            -           online               sdi              -
sdj          auto:cdsdisk   -            -           online               sdj              -
sdk          auto:cdsdisk   -            -           online               sdk              -
sdl          auto:cdsdisk   -            -           online               sdl              -
sdm          auto:cdsdisk   -            -           online               sdm              -
sdn          auto:cdsdisk   -            -           online               sdn              -
sdo          auto:cdsdisk   -            -           online               sdo              -
sdp          auto:cdsdisk   -            -           online               sdp              -</code></pre>

* **CRIANDO O DG: (emm_dg) E ATRELANDO O MESMO AOS DISCOS ACIMA**
<pre><code>root@snelnx397 # vxdg init emm_dg emm_01=sdd emm_02=sde emm_03=sdf emm_04=sdg emm_05=sdh emm_06=sdi emm_07=sdj emm_08=sdk emm_09=sdl emm_10=sdm emm_11=sdn emm_12=sdo emm_13=sdp</code></pre>

* **VERIFICANDO ESPAÇO LIVRE NO DG:**
<pre><code>root@snelnx397 # vxdg -g emm_dg free
DISK         DEVICE       TAG          OFFSET    LENGTH    FLAGS
emm_01       sdd          sdd          0         471774016 -
emm_02       sde          sde          0         314496064 -
emm_03       sdf          sdf          0         314496064 -
emm_04       sdg          sdg          0         314496064 -
emm_05       sdh          sdh          0         314496064 -
emm_06       sdi          sdi          0         314496064 -
emm_07       sdj          sdj          0         314496064 -
emm_08       sdk          sdk          0         167698784 -
emm_09       sdl          sdl          0         167698784 -
emm_10       sdm          sdm          0         167698784 -
emm_11       sdn          sdn          0         167698784 -
emm_12       sdo          sdo          0         471774016 -
emm_13       sdp          sdp          0         471774016 -</code></pre>

#### OBSERVAÇÃO - NA COLUNA [ LENGTH ] OS VALORES DOS DICOS APARECERAM DOBRADOS, SE O DISCO FOR SE 150GB, ELE APARECERÁ COMO 314496064.

* **CRIANDO OS VOLUMES:**
<pre><code>root@snelnx397 # vxassist -g emm_dg make anatel 	        314496064 emm_02
root@snelnx397 # vxassist -g emm_dg make ericsson_bin 		167698784 emm_09
root@snelnx397 # vxassist -g emm_dg make ericsson_TIMbr 	167698784 emm_08
root@snelnx397 # vxassist -g emm_dg make ericsson_gprs 		471774016 emm_01
root@snelnx397 # vxassist -g emm_dg make ericsson_interemm 	314496064 emm_07
root@snelnx397 # vxassist -g emm_dg make ericsson_sentinel 	167698784 emm_10
root@snelnx397 # vxassist -g emm_dg make ericsson_sms 		471774016 emm_12
root@snelnx397 # vxassist -g emm_dg make ericsson_srv01 	167698784 emm_11
root@snelnx397 # vxassist -g emm_dg make ericsson_voice 	471774016 emm_13
root@snelnx397 # vxassist -g emm_dg make reproc_01 		314496064 emm_03
root@snelnx397 # vxassist -g emm_dg make reproc_02 		314496064 emm_04
root@snelnx397 # vxassist -g emm_dg make reproc_03 		314496064 emm_05
root@snelnx397 # vxassist -g emm_dg make reproc_04 		314496064 emm_06</code></pre>

* **PRINTA NA TELA O STATUS DOS DISCOS:**
<pre><code>root@snelnx397 # vxprint -htg emm_dg
DG NAME         NCONFIG      NLOG     MINORS   GROUP-ID
ST NAME         STATE        DM_CNT   SPARE_CNT         APPVOL_CNT
DM NAME         DEVICE       TYPE     PRIVLEN  PUBLEN   STATE
RV NAME         RLINK_CNT    KSTATE   STATE    PRIMARY  DATAVOLS  SRL
RL NAME         RVG          KSTATE   STATE    REM_HOST REM_DG    REM_RLNK
CO NAME         CACHEVOL     KSTATE   STATE
VT NAME         RVG          KSTATE   STATE    NVOLUME
V  NAME         RVG/VSET/CO  KSTATE   STATE    LENGTH   READPOL   PREFPLEX UTYPE
PL NAME         VOLUME       KSTATE   STATE    LENGTH   LAYOUT    NCOL/WID MODE
SD NAME         PLEX         DISK     DISKOFFS LENGTH   [COL/]OFF DEVICE   MODE
SV NAME         PLEX         VOLNAME  NVOLLAYR LENGTH   [COL/]OFF AM/NM    MODE
SC NAME         PLEX         CACHE    DISKOFFS LENGTH   [COL/]OFF DEVICE   MODE
DC NAME         PARENTVOL    LOGVOL
SP NAME         SNAPVOL      DCO
EX NAME         ASSOC        VC                       PERMS    MODE     STATE
SR NAME         KSTATE

dg emm_dg       default      default  13000    1635992414.45.snelnx397

dm emm_01       sdd          auto     65536    471774016 -
dm emm_02       sde          auto     65536    314496064 -
dm emm_03       sdf          auto     65536    314496064 -
dm emm_04       sdg          auto     65536    314496064 -
dm emm_05       sdh          auto     65536    314496064 -
dm emm_06       sdi          auto     65536    314496064 -
dm emm_07       sdj          auto     65536    314496064 -
dm emm_08       sdk          auto     65536    167698784 -
dm emm_09       sdl          auto     65536    167698784 -
dm emm_10       sdm          auto     65536    167698784 -
dm emm_11       sdn          auto     65536    167698784 -
dm emm_12       sdo          auto     65536    471774016 -
dm emm_13       sdp          auto     65536    471774016 -

v  anatel       -            ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl anatel-01    anatel       ENABLED  ACTIVE   314496064 CONCAT   -        RW
sd emm_02-01    anatel-01    emm_02   0        314496064 0        sde      ENA

v  ericsson_TIMbr -          ENABLED  ACTIVE   167698784 SELECT   -        fsgen
pl ericsson_TIMbr-01 ericsson_TIMbr ENABLED ACTIVE 167698784 CONCAT -      RW
sd emm_08-01    ericsson_TIMbr-01 emm_08 0     167698784 0        sdk      ENA

v  ericsson_bin -            ENABLED  ACTIVE   167698784 SELECT   -        fsgen
pl ericsson_bin-01 ericsson_bin ENABLED ACTIVE 167698784 CONCAT   -        RW
sd emm_09-01    ericsson_bin-01 emm_09 0       167698784 0        sdl      ENA

v  ericsson_gprs -           ENABLED  ACTIVE   471774016 SELECT   -        fsgen
pl ericsson_gprs-01 ericsson_gprs ENABLED ACTIVE 471774016 CONCAT -        RW
sd emm_01-01    ericsson_gprs-01 emm_01 0      471774016 0        sdd      ENA

v  ericsson_interemm -       ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl ericsson_interemm-01 ericsson_interemm ENABLED ACTIVE 314496064 CONCAT - RW
sd emm_07-01    ericsson_interemm-01 emm_07 0  314496064 0        sdj      ENA

v  ericsson_sentinel -       ENABLED  ACTIVE   167698784 SELECT   -        fsgen
pl ericsson_sentinel-01 ericsson_sentinel ENABLED ACTIVE 167698784 CONCAT - RW
sd emm_10-01    ericsson_sentinel-01 emm_10 0  167698784 0        sdm      ENA

v  ericsson_sms -            ENABLED  ACTIVE   471774016 SELECT   -        fsgen
pl ericsson_sms-01 ericsson_sms ENABLED ACTIVE 471774016 CONCAT   -        RW
sd emm_12-01    ericsson_sms-01 emm_12 0       471774016 0        sdo      ENA

v  ericsson_srv01 -          ENABLED  ACTIVE   167698784 SELECT   -        fsgen
pl ericsson_srv01-01 ericsson_srv01 ENABLED ACTIVE 167698784 CONCAT -      RW
sd emm_11-01    ericsson_srv01-01 emm_11 0     167698784 0        sdn      ENA

v  ericsson_voice -          ENABLED  ACTIVE   471774016 SELECT   -        fsgen
pl ericsson_voice-01 ericsson_voice ENABLED ACTIVE 471774016 CONCAT -      RW
sd emm_13-01    ericsson_voice-01 emm_13 0     471774016 0        sdp      ENA

v  reproc_01    -            ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl reproc_01-01 reproc_01    ENABLED  ACTIVE   314496064 CONCAT   -        RW
sd emm_03-01    reproc_01-01 emm_03   0        314496064 0        sdf      ENA

v  reproc_02    -            ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl reproc_02-01 reproc_02    ENABLED  ACTIVE   314496064 CONCAT   -        RW
sd emm_04-01    reproc_02-01 emm_04   0        314496064 0        sdg      ENA

v  reproc_03    -            ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl reproc_03-01 reproc_03    ENABLED  ACTIVE   314496064 CONCAT   -        RW
sd emm_05-01    reproc_03-01 emm_05   0        314496064 0        sdh      ENA

v  reproc_04    -            ENABLED  ACTIVE   314496064 SELECT   -        fsgen
pl reproc_04-01 reproc_04    ENABLED  ACTIVE   314496064 CONCAT   -        RW
sd emm_06-01    reproc_04-01 emm_06   0        314496064 0        sdi      ENA</code></pre>


### ADICIONAR OS VXFS NO FSTAB:
<pre><code>root@snelnx397 # vim /etc/fstab

# NOTE: When adding or modifying VxFS or VxVM entries, add '_netdev'
# to the mount options to ensure the filesystems are mounted after VxVM and
# VxFS have started.

/dev/vx/dsk/emm_dg/anatel               /ericsson/anatel_NEW    vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_TIMbr       /ericsson/TIMbr         vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_bin         /ericsson/emm_bin       vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_gprs        /ericsson/gprs          vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_interemm    /ericsson/interemm      vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_sentinel    /var/opt/sentinel       vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_sms         /ericsson/sms           vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_srv01       /ericsson/emm_srv01     vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/ericsson_voice       /ericsson/voice         vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/reproc_01            /reproc_01              vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/reproc_02            /reproc_02              vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/reproc_03            /reproc_03              vxfs            _netdev,noatime         2 0
/dev/vx/dsk/emm_dg/reproc_04            /reproc_04              vxfs            _netdev,noatime         2 0</code></pre>

* **FORMATANDO O VXFS:**
<pre><code>root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/anatel
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_TIMbr
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_bin
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_gprs
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_interemm
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_sentinel
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_sms
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_srv01
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_voice
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_01
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_02
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_03
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_04    
	version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_TIMbr
    version 7 layout
    167698784 sectors, 83849392 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_bin
    version 7 layout
    167698784 sectors, 83849392 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_gprs
    version 7 layout
    471774016 sectors, 235887008 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_interemm
    version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_sentinel
    version 7 layout
    167698784 sectors, 83849392 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_sms
    version 7 layout
    471774016 sectors, 235887008 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_srv01
    version 7 layout
    167698784 sectors, 83849392 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/ericsson_voice
    version 7 layout
    471774016 sectors, 235887008 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_01
    version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_02
    version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_03
    version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported
root@snelnx397 # mkfs.vxfs /dev/vx/rdsk/emm_dg/reproc_04
    version 7 layout
    314496064 sectors, 157248032 blocks of size 1024, log size 65536 blocks
    largefiles supported</code></pre>

* **MONTAR OS VXFS:**
<pre><code>root@snelnx397 # mount -a</code></pre>

* **VALIDAR SE OS MESMOS FORAM MONTADOS:**
<pre><code>root@snelnx397 # df -hTP | grep -i vx | grep -i -v tmp
/dev/vx/dsk/emm_dg/anatel 				vxfs  150G  103M  141G   1% /ericsson/anatel_NEW
/dev/vx/dsk/emm_dg/ericsson_TIMbr 		vxfs   80G   86M   75G   1% /ericsson/TIMbr
/dev/vx/dsk/emm_dg/ericsson_bin 		vxfs   80G   86M   75G   1% /ericsson/emm_bin
/dev/vx/dsk/emm_dg/ericsson_gprs 		vxfs  225G  122M  211G   1% /ericsson/gprs
/dev/vx/dsk/emm_dg/ericsson_interemm 	        vxfs  150G  103M  141G   1% /ericsson/interemm
/dev/vx/dsk/emm_dg/ericsson_sentinel 	        vxfs   80G   86M   75G   1% /var/opt/sentinel
/dev/vx/dsk/emm_dg/ericsson_sms 		vxfs  225G  122M  211G   1% /ericsson/sms
/dev/vx/dsk/emm_dg/ericsson_srv01 		vxfs   80G   86M   75G   1% /ericsson/emm_srv01
/dev/vx/dsk/emm_dg/ericsson_voice 		vxfs  225G  122M  211G   1% /ericsson/voice
/dev/vx/dsk/emm_dg/reproc_01 			vxfs  150G  103M  141G   1% /reproc_01
/dev/vx/dsk/emm_dg/reproc_02 			vxfs  150G  103M  141G   1% /reproc_02
/dev/vx/dsk/emm_dg/reproc_03 			vxfs  150G  103M  141G   1% /reproc_03
/dev/vx/dsk/emm_dg/reproc_04 			vxfs  150G  103M  141G   1% /reproc_04
root@snelnx397 #</code></pre>

Done!
