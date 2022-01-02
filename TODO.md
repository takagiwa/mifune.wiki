* remote_board の予備のスルーホールを通常サイズにする。
* remote_board の FPGA ボードのライブラリを修正する
* remote_board の uart に USB-UART をつなげられるようにする。
* remote_board の jtag はピンヘッダでの接続もできるようにしておく。TE0790 の配列がいいか。
* remote_board に 12V 電源を用意する。Raspberry Pi に電源を供給する。
* remote_board に冷却ファン用の電源コネクタ2～3個と取り付けねじ穴を用意する。
* LED の抵抗を大きめにする。
* remote_board に電源のスルーホールも用意する。
* local_board の LED のパッドを修正する
* local_board の集合抵抗をもっと大きなものにするかバラバラにする。
* FPGA ボード向けのパッドも大きいものがあれば入れ替える
* local_board の余りのスルーホールは PMOD に。
* remote_board の各 FPGA ボードは電源を制御できるようにするか？