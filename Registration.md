# コンテンツの登録・削除方法
<div align="center"><a href="http://podcastle.jp/">PodCastle</a> - <a href="https://github.com/ongacrest/podcastle/wiki/FrontPage">Podcastelとは</a> - <a href="https://github.com/ongacrest/podcastle/wiki/Help">使い方</a> - <a href="https://github.com/ongacrest/podcastle/wiki/Registration">コンテンツの登録・削除方法</a> - <a href="https://github.com/ongacrest/podcastle/wiki/Credit">クレジット</a> - <a href="https://github.com/ongacrest/podcastle/wiki/History">開発履歴</a> - <a href="https://github.com/ongacrest/podcastle/wiki/Publications">学術情報</a></div>
<br>
下記の手順で、インターネット上で既に公開されている話し声を中心としたコンテンツ（動画音声データ）を登録できます。

* 登録における注意事項

- 動画共有サービス（ニコニコ動画、YouTube、Ustream）の動画やチャンネル（マイリスト、ユーザ）のURL、ポッドキャストのRSSのURL、単独の動画音声ファイル（mp3, mp4など）のURLを登録可能です。登録できない場合には、PodCastle管理者 (podcastle-ml at aist.go.jp) 宛にご相談下さい。
- 登録直後は音声認識結果が表示されませんが、順次音声認識されます。
- 混雑の度合いによって、数時間から数日待つ必要がある場合があります。
- '''話し声（音声）が中心でないコンテンツ（たとえば歌声・音楽を中心としたコンテンツ）は対象外'''です。コンテンツが「歌詞付の楽曲（歌）」単独の場合で、かつ、そのmp3ファイルのURLが判明していれば、[[能動的音楽鑑賞サービスSongle|http://songle.jp]]に登録頂ければ幸いです。
- 産業技術総合研究所では歌声の歌詞を認識する研究もしていますが、'''PodCastle上では歌詞は正しく認識できません。'''
- 人間にも聞き取りにくい音声（残響や雑音が多い音声）は、ほとんど音声認識できないことがあります。
- 日本語のコンテンツは、[[日本語版PodCastle|http://podcastle.jp]]にご登録下さい。
- 英語のコンテンツは、[[英語版PodCastle|http://en.podcastle.jp]]にご登録下さい。
- 日本語、英語以外の言語にも、今後対応していくことを検討していますが、現状では音声認識できません。
- PodCastle上で動画音声データを閲覧する場合には、PodCastleを経由せずに、元の配信サイトから直接再生されます。'''元の動画音声データが削除されていると、再生できません。'''
- 公序良俗に反するコンテンツは、登録しないで下さい。

* 動画共有サイト上の動画をPodCastleに登録する方法

- [[コンテンツ登録|http://podcastle.jp/podcasts/new]]のページで、ニコニコ動画、YouTube、Ustream上の各動画のURLや、複数の動画を含むマイリスト、チャンネル、ユーザa（PodCastle上では総称として「チャンネル」と呼びます）のURLを入力すると、その場で登録されます。

* 動画共有サイト上の動画をPodCastleから削除する方法

- 閲覧・編集画面の上部にある削除依頼を押します。コンテンツ権利者の方が、ご自身のコンテンツを登録して欲しくない場合、お手数ですがその旨を記入して送信ボタンを押して頂けるようお願い致します。折り返し確認のご連絡を致しますので、連絡先等も記入頂けるようお願い致します。PodCastle管理者 (podcastle-ml at aist.go.jp) 宛に直接メールでご連絡頂いても結構です。

- コンテンツ権利者の方でなくても、公序良俗に反するような不適切な内容を見つけた場合には、その旨を記入して削除依頼頂けるとありがたいです（その場合、連絡先等の記入は不要です）。

- 複数の動画を含むマイリスト、チャンネル、ユーザを削除する必要がある場合には、お手数ですが、PodCastle管理者 (podcastle-ml at aist.go.jp) 宛に直接メールでご連絡頂いるとありがたいです。

* ポッドキャストをPodCastleに登録する方法

- [[コンテンツ登録|http://podcastle.jp/podcasts/new]]のページで、[[RSSフィード|http://ja.wikipedia.org/wiki/RSS]]のURLを入力すると、その場で登録されます。

* ポッドキャストをPodCastleから削除する方法

- ご自身が提供されているポッドキャストの[[RSSフィード|http://www.rssboard.org/rss-specification]]のXMLを編集し、 [[copyrightのelement|http://www.rssboard.org/rss-specification#optionalChannelElements]] (Optional channel elementsの一つ) 中の任意の場所に '' [noindex] '' の9文字を書くと、PodCastle上から削除されます。
- 過去に登録されていたポッドキャストが削除されるだけでなく、将来に渡ってそのRSSフィードのポッドキャストが登録されなくなります。
- '' [noindex] '' の9文字を消せば、再びPodCastle上で閲覧可能となります。
- 上記の方法で削除できない場合、あるいは、それ以外のご事情で削除が必要な場合には、下記アドレスまでメールをお送り下さい。
-- e-mail: '''podcastle-ml at aist.go.jp''' (「 at 」を「@」に置き換えて下さい)
- '' [noindex] '' の記入例
{{{
<channel>
	<title>ポッドキャストのタイトル</title>
	<link>http://podcastle.jp</link>
	<description>ポッドキャストのRSSフィードの例</description>
	<copyright>AIST, Japan. [noindex]</copyright>
	...
<item>
...
</item>
</channel>
}}}

* 単独の動画音声ファイルをPodCastleに登録する方法

- [[コンテンツ登録|http://podcastle.jp/podcasts/new]]のページで、Webサーバ上で公開されている単独の動画音声ファイルのURLを入力すると、その場で登録されます。そのタイトルや概要、公開日の情報（メタデータ）も入力をすると、閲覧・編集画面に適切にそれらの情報が表示されます。その内容に関連するWebページ（例えば、そのURLが記載されているWebページ）がもしあれば、そのURLも入力下さい。

* 単独の動画音声ファイルをPodCastleから削除する方法

- 上記の「動画共有サイト上の動画をPodCastleから削除する方法」と同様の手順で削除依頼をお願い致します。
