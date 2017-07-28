# Tex Live Download

`$ curl -O http://ftp.ktug.org/tex-archive/systems/texlive/tlnet/install-tl-unx.tar.gz`
`$ tar zxvf install-tl-unx.tar.gz`


#  Tex Live Install

`$ cd install-tl-20140610`
`$ sudo ./install-tl --repository http://ftp.ktug.org/tex-archive/systems/texlive/tlnet/`

# Tex Live link create

`$ sudo ln -s /usr/local/texlive/2014/bin/x86_64-linux/ /usr/texbin`

# path setting

`$ vi .profile`

`PATH=/usr/texbin:$PATH`

`MANPATH=/usr/local/texlive/2014/texmf-dist/doc/man:$MANPATH`

`INFOPATH=/usr/local/texlive/2014/texmf-dist/doc/info:$INFOPATH`

`$ source ~/.profile`

# tlmgr update 
`sudo -i tlmgr update --self --all`







