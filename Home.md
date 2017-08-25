Welcome to the trec-car-release wiki!

Using softlinks:
ln -s # soft links

First things first.

clone media-wiki-annotate and trec-car-release

1. Media-wiki-annotate (this is the set of tool that need to be updated):

Everytime:

go into the folder

git pull
git submodule update --recursive --init
cabal update
cabal new-build all
./mk-cabal-bin.sh

2. Next step: download a Wikipedia DUMP

Then go into your trec-car-release folder

git pull

or

git pull origin master
git merge master

modify the path in Makefile (the url and the bin)

go into screen

make download

3. Setup the tools for the specific dump

go into folder where you downloaded file (in dump -> language ->)

git clone https://github.com/TREMA-UNH/trec-car-release release-v1.5.1

makefile and make.sh --> change the bin dir pointing to media-wiki-annotate

add embeddings:
example:
~/work/resources/MultiLingual-Embeddings/IT/wiki.it.vec

4. Produce the .cbor files

read the run instructions, then:

do raw

then all (learn how to modify it and remove the filters on size)

5. Create an index

set the bin, for example:

bin=/home/fede/work/projects/LREC/mediawiki-annotate/bin

then:

$bin/graph-expansion-build-kb-index -h

you can build an index of paragraphs, entities, etc.

you query the index using a json file

This is the format:

{"queryDocListContent":[{"queryDocPageId":"page","queryDocQueryText":"text","queryDocQueryId”:”example q1"}]}