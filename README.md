# 盐雾比对试验的盲样换位与结果仲裁

## 现场口径

rack L/R 为同舱的合成架位。assignments 是保管岗收到的实际贴标且只对 round 生效。measurements 代表读数岗；老舱记录没有单杯。reference.range 表示架位差的现场可证区间。letters 是委托方已经收到的独立附件或比对。现场顺序用 at，输入列表顺序为来件次序。 periods 给某架位共用的参考时段；proofs 的 bridge-confirmed 证明给定轮可使用标记的上次参考。reserve 为独立留样实物，incoming 为需占用实物的请求。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。
