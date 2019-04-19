**** 【Python】Word2Vecの使い方****

Wikipediaの記事本文が欲しいので、

$ curl https://dumps.wikimedia.org/jawiki/latest/jawiki-latest-pages-articles.xml.bz2 -o jawiki-latest-pages-articles.xml.bz2
として記事本文のXMLファイルをダウンロードします。
テキストデータですが容量が2GB以上あるので、ダウンロードにかなり時間が掛かります。

そして、XMLファイルをパースして記事本文だけを取り出します。
今回はWikiExtractorというGithub(https://github.com/attardi/wikiextractor)で公開されているフリーのソフトウェアを利用しました。
使い方はREADMEにも記載されていますが、インストールしてコマンド一発叩くだけです。

$ brew install nkf
$ python setup.py install
$ python WikiExtractor.py jawiki-latest-pages-articles.xml.bz2
こちらもダウンロードと同様にかなり時間が掛かります。
結果はtextディレクトリ配下に

というように数千ファイルに分割されて出力されますが、

$ find text/ | grep wiki | awk '{system("cat "$0" >> wiki.txt")}'
のようにawkとcatコマンドを使えば一つのファイルに一発で集約できます。
なお、WikiExtractorは英語のWikipediaのデータを想定して開発されたものだと思いますが、日本語のWikipediaのデータでも問題なくパースできました。

これでコーパスの用意は完了です。


これはMeCabを使えば、すぐにできます。なお、MeCabのインストール方法は割愛します。

$ mecab -d /usr/lib/mecab/dic/mecab-ipadic-neologd -Owakati wiki.txt -o wiki_wakati.txt
ただ、原因はよく分かりませんが、このままだとwiki_wakati.txtにバイナリ文字が混じってしまいます。
このため、nkfコマンドを使ってuft-8にビシッと揃えます。

$ nkf -w --overwrite wiki_wakati.txt
コーパスを分かち書きにできれば、モデルを作成します。



loggingを使えば、モデル作成の進捗状況が標準出力に表示されるのでお薦めです。
また、size, min_count, windowなどのパラメータの意味についてはマニュアルをご覧下さい。

from gensim.models import word2vec
import logging

logging.basicConfig(format='%(asctime)s : %(levelname)s : %(message)s', level=logging.INFO)
sentences = word2vec.Text8Corpus('./wiki_wakati.txt')

model = word2vec.Word2Vec(sentences, size=200, min_count=20, window=15)
model.save("./wiki.model")
wiki.modelが作成したモデルです。
これでモデルの作成は完了です。


Word2Vecの活用事例
類義語の発見
Word2Vecを使えば、類義語を見つけることができます。
例えば、講義の類義語を見つけたい場合、次のように数行書くだけです。

from gensim.models import word2vec

model = word2vec.Word2Vec.load("./wiki.model")
results = model.wv.most_similar(positive=['講義'])
for result in results:
    print(result)
結果は以下のようになります。
コサイン類似度が高い順に並んでおり、概ね良さそうな結果になっていますね。

('授業', 0.6795130968093872)
('講読', 0.6785069704055786)
('講演', 0.662272572517395)
('講話', 0.6550379991531372)
('聴講', 0.6494878530502319)
('講座', 0.6335989832878113)
('レクチャー', 0.6315985918045044)
('復習', 0.580752968788147)
('進講', 0.5763939619064331)
('大学院生', 0.5596680641174316)

