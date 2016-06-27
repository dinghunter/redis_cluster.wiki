
redis cluster install

##1.yum install -y gcc  zlib-devel



##2.install openssl

#download openssl :wget https://www.openssl.org/source/openssl-1.0.1t.tar.gz

tar -zxvf openssl-1.0.1t.tar.gz

cd openssl-1.0.1t

./config -fPIC --prefix=/usr/local/openssl enable-shared  

make depend

make && make install

openssl version



##3 install ruby

tar -zvxf ruby-2.1.9.tar.gz 

cd ruby-2.1.9

./configure  --with-openssl-dir=/usr/local/openssl

make && make install

ruby -v




install rubygems

unzip rubygems-2.6.6.zip 
cd rubygems-2.6.6
ruby setup.rb 
gem -v

cd /ruby-2.1.9/ext/
ruby extconf.rb
make && make install


gem install  redis -V



cluster

tar -zxvf redis-3.2.1.tar.gz 
cd /redis-3.2.1
make && make install
