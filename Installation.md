# Setup environment
## Mac OSX
```
brew install nodejs
npm install -g n
sudo n latest
brew install mecab mecab-ipadic cabocha
```

## general
## crfpp
- https://taku910.github.io/crfpp/
```
wget https://drive.google.com/uc?id=0B4y35FiV1wh7QVR6VXJ5dWExSTQ -O CRF++-0.58.tar.gz
tar -xvf CRF++-0.58.tar.gz
cd CRF++-0.58
./configure
make
sudo make install
cd ..
```

## mecab
- http://taku910.github.io/mecab/
```
wget https://drive.google.com/uc?id=0B4y35FiV1wh7cENtOXlicTFaRUE -O mecab-0.996.tar.gz
tar -xvf mecab-0.996.tar.gz
cd mecab-0.996
./configure
make
sudo make install
cd ..
```

## mecab-ipadic
- http://taku910.github.io/mecab/
```
wget https://drive.google.com/uc?id=0B4y35FiV1wh7MWVlSDBCSXZMTXM -O mecab-ipadic-2.7.0-20070801.tar.gz
tar -xvf mecab-ipadic-2.7.0-20070801.tar.gz
cd mecab-ipadic-2.7.0-20070801
./configure --with-charset=utf8
make
sudo make install
cd ..
```

## cabocha
- https://taku910.github.io/cabocha/
- https://drive.google.com/drive/folders/0B3Oy31CkE6qvNGdaanBYNGM2NWM?usp=sharing
```
wget https://drive.google.com/uc?id=0B3Oy31CkE6qvS0FBelltUlJsR00 -O cabocha-0.69.tar.gz
wget https://drive.google.com/uc?id=0B3Oy31CkE6qvMlpTaEpSU0hRMkU -O cabocha-model.tar.gz
tar xvf cabocha-0.69.tar.gz
tar xvf cabocha-model.tar.gz
mv model cabocha-0.69/
cd cabocha-0.69
./configure  --with-charset=utf8
make
sudo make install
```

## sample jawiki vector for word2vec
```
wget https://drive.google.com/uc?id=0B3Oy31CkE6qvNlktc002Rl9Bdmc -O vectors-jawiki-20170215-001.bin
```

## ubuntu 16.04
```
sudo apt install npm
sudo npm install -g n
sudo n latest
sudo npm install -g typescript

sudo apt install mecab libmecab-dev mecab-ipadic-utf8

# in root dir of deborah repository
npm install
```