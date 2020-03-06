Running dsc-datatool in CentOS8

I have build dsc-datatool in CentOS8 using the following instructions, and gave me a positive result in using dsc-datatool:

`sudo dnf install perl-XML-Simple \`  
`perl-YAML \`  
`perl-NetAddr-IP  \`  
`perl-App-cpanminus \`  
`perl-Module-Find \`  
`perl-LWP-Protocol-https`

`sudo cpanm --notest IP::Authority IP::Country::Fast common::sense YAML::Tiny XML::LibXML::Simple`

`perl Makefile.PL`  
`make`  
`sudo make install`

