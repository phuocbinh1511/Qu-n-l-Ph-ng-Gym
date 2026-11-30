import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private lateinit var txtSinhVien: TextView
    private lateinit var edtTen: EditText
    private lateinit var edtSoLuong: EditText
    private lateinit var btnGhiNhan: Button
    private lateinit var btnXoa: Button
    private lateinit var txtKetQua: TextView
    private lateinit var txtMaLuot: TextView
    private lateinit var txtTong: TextView
    private lateinit var txtConLai: TextView

    var luotCuoi_2203: LuotNhan? = null
    var phienHienTai_2203: PhienNhan = PhienNhan(0)
    private var soThuTu_2203: Int = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        txtSinhVien = findViewById(R.id.txtSinhVien)
        edtTen = findViewById(R.id.edtTen)
        edtSoLuong = findViewById(R.id.edtSoLuong)
        btnGhiNhan = findViewById(R.id.btnGhiNhan)
        btnXoa = findViewById(R.id.btnXoa)
        txtKetQua = findViewById(R.id.txtKetQua)
        txtMaLuot = findViewById(R.id.txtMaLuot)
        txtTong = findViewById(R.id.txtTong)
        txtConLai = findViewById(R.id.txtConLai)

        txtSinhVien.text = "Hà Phước Bình - 2415053122203 - TRY20"
        capNhatTrangThaiSucChua_2203()

        btnGhiNhan.setOnClickListener {
            ghiNhan_2203()
        }

        btnXoa.setOnClickListener {
            xoa_2203()
        }
    }

    fun ghiNhan_2203() {
        edtTen.error = null
        edtSoLuong.error = null

        val tenChuan = edtTen.text.toString().chuanHoaTen_2203()
        if (tenChuan.length !in 2..40) {
            edtTen.error = "Tên phải dài từ 2 đến 40 ký tự"
            luotCuoi_2203 = null
            txtKetQua.text = ""
            txtMaLuot.text = ""
            return
        }

        val slChuoi = edtSoLuong.text.toString().trim()
        val sl = slChuoi.toIntOrNull()
        if (sl == null || sl !in 1..9) {
            edtSoLuong.error = "Số lượng phải là số nguyên từ 1 đến 9"
            luotCuoi_2203 = null
            txtKetQua.text = ""
            txtMaLuot.text = ""
            return
        }

        val tongMoi = phienHienTai_2203.daNhan_2203 + sl
        if (tongMoi > 9) {
            edtSoLuong.error = "Vượt sức chứa 9 (còn lại ${9 - phienHienTai_2203.daNhan_2203})"
            luotCuoi_2203 = null
            txtKetQua.text = ""
            txtMaLuot.text = ""
            return
        }

        soThuTu_2203++
        val maMoi = QuyTacPhieu_2203.taoMaPhieu_2203(soThuTu_2203)

        luotCuoi_2203 = LuotNhan(
            maLuot_2203 = maMoi,
            hoTen_2203 = tenChuan,
            soLuong_2203 = sl
        )
        phienHienTai_2203 = PhienNhan(daNhan_2203 = tongMoi)

        val hienTai = luotCuoi_2203
if (hienTai != null) {
            txtKetQua.text = "Xin chào ${hienTai.hoTen_2203}, số lượng: ${hienTai.soLuong_2203}"
            txtMaLuot.text = "Mã lượt: ${hienTai.maLuot_2203}"
        }
        capNhatTrangThaiSucChua_2203()
    }

    fun xoa_2203() {
        edtTen.setText("")
        edtSoLuong.setText("")
        edtTen.error = null
        edtSoLuong.error = null
        txtKetQua.text = ""
        txtMaLuot.text = ""
        luotCuoi_2203 = null
        phienHienTai_2203 = PhienNhan(0)
        capNhatTrangThaiSucChua_2203()
    }

    private fun capNhatTrangThaiSucChua_2203() {
        val daNhan = phienHienTai_2203.daNhan_2203
        val conLai = 9 - daNhan
        txtTong.text = "Tổng đã nhận: $daNhan"
        txtConLai.text = "Chỗ còn lại: $conLai"
    }
}
package com.ute.viechoc_2415053122203

import java.io.Serializable

data class CongViec(
    val id: Int,
    val tieuDe: String,
    val nhom: String,
    val soPhut: Int,
    val daHoanThanh: Boolean = false,
    // 2 thuộc tính tự chọn theo yêu cầu đề
    val mucDoUuTien: String = "Trung bình",
    val ghiChu: String = ""
) : Serializable
