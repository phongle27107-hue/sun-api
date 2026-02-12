const express = require("express");
const cors = require("cors");

const app = express();
app.use(cors());

app.get("/sun/sicbo", (req, res) => {
    res.json({
        phien: "2418327",
        xuc_xac_1: 2,
        xuc_xac_2: 5,
        xuc_xac_3: 4,
        tong: 11,
        ket_qua: "Tài",
        phien_hien_tai: "2418328",
        du_doan: "Xỉu",
        dudoan_vi: "4,5,10"
    });
});

app.get("/", (req, res) => {
    res.send("API Sun Sicbo đang chạy");
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log("Server running on port " + PORT);
});
