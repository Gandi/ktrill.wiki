## Step 1: Get the code
Clone github repositories
### Kernel:
`$ git clone` [https://github.com/Gandi/ktrill.git](https://github.com/Gandi/ktrill.git)
<br>
`$ cd ktrill`
<br>
`$ git checkout devel`
### Quagga:
` $ git clone` [https://github.com/Gandi/quagga.git](https://github.com/Gandi/quagga.git)
<br>
`$ cd quagga`
<br>
`$ git checkout dev_trill`

### Bridge-utils:
`$ git clone` [https://github.com/Gandi/bridge-utils.git](https://github.com/Gandi/bridge-utils.git)
<br>
`$ cd bridge-utils`
<br>
`$ git checkout trill`

## Setp 2: compile
### Kernel:
Compile the kernel with these options
<br>
`CONFIG_TRILL=y`
<br>
`CONFIG_TRILL_VNT=y`

### Quagga:
In order to compile the Quagga daemon, these packages are required :
`libncurses5-dev libreadline-dev texlive-latex-base texlive-generic-recommended 
libcap-dev texinfo (>= 4.7) imagemagick ghostscript groff
autotools-dev hardening-wrapper libpcre3-dev gawk chrpath libsnmp15 
libsnmp-dev libtool`
<br>and<br>
`libpam0g-dev or libpam-dev`
<br>
`libnl3-dev or libnl-genl-3-dev or libnl-3-dev`
<br>
Use this compile command
<br>
`$ cd quagga`
<br>
`$ ./bootstrap.sh && ./configure --localstatedir=/var/run/quagga --enable-isisd --enable-trilld --enable-trilld-monitoring --disable-ipv6 --disable-ospfd  --disable-ospfclient --disable-ripd --disable-babeld --disable-bgpd && make && make install`

### Bridge-utils:
`$ cd bridge-utils`
<br>
`$ autoconf && ./configure && make && make install`

## Step 3: Use

### Kernel:
Boot on compiled kernel

### Quagga:
`ZEBRA_CONF=` [zebra.conf.sample] (https://github.com/Gandi/quagga/blob/dev_trill/zebra/zebra.conf.sample)
<br>
`TRILLD_CONF =` [trilld.conf.sample] (https://github.com/Gandi/quagga/blob/dev_trill/isisd/trilld.conf.sample)
<br>
`$ zebra -f $ZEBRA_CONF -P 2121 -u quagga -d`
<br>
`$ trilld -f $TRILLD_CONF -P 2021 -u quagga -d`

### Bridge-utils:
Available new commands<br>
` brctl   trill            <bridge> {on|off}       turn trill on/off`
<br>
`brctl   setvni           <bridge> <port> <vni>   set virtual network id`
<br>
`brctl   delvni           <bridge> <port>         delete virtual network id`
<br>
`brctl   showvs           <bridge>                show vitrual network id`
<br>
`brctl   showmacs_nick    <bridge>                show a list of mac addrs and correspondant nick `(experimental)


### NB :
you need a correct port flag configuration:
<br>
4 -> access port (where native flow is expected)
<br>
8 -> trunk port  (where trill flow is expected)
<br>
example:
<br>
`echo 4 > /sys/class/net/veth0/brport/trill_state`
<br>
`echo 8 > /sys/class/net/eth0/brport/trill_state`
<br>
For the access port  tag is not mandatory when vni are used
<br>
`brctl   setvni           <bridge> <port> <vni>`

## Documentation 
For more details view these documents: 
<br>
[Computer Network paper ](http://www.sciencedirect.com/science/article/pii/S1389128614000851)
<br>
[Kernel recipes 2013 presentation slides](http://pres.gandi.net/kr2013/#/)
<br>
[Dot scale youtube presentation](https://www.google.fr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCIQtwIwAA&url=http%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXvQPo5gZ-F4&ei=BcLQU-a7GerZ0QXcm4HYCw&usg=AFQjCNGQj4e0hP2SB-Cp9OT8xs28QSxSng&sig2=-5EURe48GwrNYRKq6VknqA&bvm=bv.71667212,d.d2k)

## Main Contributors 
<a href="mailto:ahmed[at]gandi.net">Ahmed Amamou</a>
<br>
<a href="mailto:kamel[at]gandi.net">Kamel Haddadou</a>
<br>
<a href="mailto:william[at]gandi.net">William Dauchy</a>