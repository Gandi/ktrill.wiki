# Step 1: Get the code
clone github repositories
### Kernel part:
`$ git clone` [https://github.com/Gandi/ktrill.git](https://github.com/Gandi/ktrill.git)
<br>
`$ cd ktrill`
<br>
`$ git checkout devel`
### Quagga part:
` $ git clone` [https://github.com/Gandi/quagga.git](https://github.com/Gandi/quagga.git)
<br>
`$ cd quagga`
<br>
`$ git checkout dev_trill`

### Bridge-utils part:
`$ git clone` [https://github.com/Gandi/bridge-utils.git](https://github.com/Gandi/bridge-utils.git)
<br>
`$ cd bridge-utils`
<br>
`$ git checkout trill`

# Setp 2: compile

### Kernel part
Compile the kernel with these options

`CONFIG_TRILL=y`
<br>
`CONFIG_TRILL_VNT=y`

### Quagga part:
use this compile command
`$ cd quagga`
<br>
`$ ./bootstrap.sh && ./configure --localstatedir=/var/run/quagga --enable-isisd --enable-trilld --disable-ipv6 --disable-ospfd  --disable-ospfclient --disable-ripd --disable-babeld --disable-bgpd && make && make install`

### Bridge-utils part:

`$ cd bridge-utils`
<br>
`$ autoconf && ./configure && make && make install`

# Step 3: Use

### Kernel part :
Boot on compiled kernel

### Quagga part :
`ZEBRA_CONF=` [zebra.conf.sample] (https://github.com/Gandi/quagga/blob/dev_trill/zebra/zebra.conf.sample)
<br>
`TRILLD_CONF =` [trilld.conf.sample] (https://github.com/Gandi/quagga/blob/dev_trill/isisd/trilld.conf.sample)
<br>
`$ zebra -f $ZEBRA_CONF -P 2121 -u quagga -d`
<br>
`$ trilld -f $TRILLD_CONF -P 2021 -u quagga -d`

### Bridge-utils part:
Available new commands
` brctl   trill            <bridge> {on|off}       turn trill on/off`
<br>
`brctl   setvni           <bridge> <port> <vni>   set virtual network id`
<br>
`brctl   delvni           <bridge> <port>         delete virtual network id`
<br>
`brctl   showvs           <bridge>                show vitrual network id`
<br>
`brctl   showmacs_nick    <bridge>                show a list of mac addrs and correspondant nick `(experimental)


NB :
This configuration works automatically for xen envirement for other virtualisation envirement vm interface need to be correctly flagged 
<br>
`echo 2 > /sys/class/net/<INTERFACE>/brport/trill_state`
<br>
or just append a vni ID  to it using
<br>
`brctl   setvni           <bridge> <port> <vni>`


# Documentation 
For more detail view these can see
<br>
[computer network paper ](http://www.sciencedirect.com/science/article/pii/S1389128614000851)
<br>
[Kernel recipes 2013 presentation slides](http://pres.gandi.net/kr2013/#/)
<br>
[Dot scale youtube presentation](https://www.google.fr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCIQtwIwAA&url=http%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXvQPo5gZ-F4&ei=BcLQU-a7GerZ0QXcm4HYCw&usg=AFQjCNGQj4e0hP2SB-Cp9OT8xs28QSxSng&sig2=-5EURe48GwrNYRKq6VknqA&bvm=bv.71667212,d.d2k)

# Main Contributors 
<a href="mailto:ahmed[at]gandi.net">Ahmed Amamou</a>
<br>
<a href="mailto:kamel[at]gandi.net">Kamel Haddadou</a>
<br>
<a href="mailto:william[at]gandi.net">William Dauchy</a>
