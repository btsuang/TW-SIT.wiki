Q/A:

之前跑的AMIP runs差不多都已經完成，想做一個一樣設定的HiRAM/SIT AMIP integration，之前有跑過一個月，但是SiT會輸出很多檔案跟很多變數，用mppnccombine合併會有問題，想請問是否已經改成ice只輸出一個檔案？另外，如果要積分一個AMIP實驗，是否可以減少SiT變數輸出？目前ice輸出檔案太大了

1) Yes. I have changed the setup of ice component to have only one output.

2) In addition, the grid unmatched problem for ice model output can be solved by fregrid using the command as

gaea7:/c192_dpc_sit_m2_5d5d5d_v0.50_test/history/19800104 > fregrid --input_mosaic ../../work/INPUT/ocean_mosaic.nc --nlon 720 --nlat 360 --input_file 19800104.ice_daily.nc --output_file 19800104.ice_daily.ll.nc --scalar_field wt,ws

which regrid data to regular lat and lon

3) I have reduced the number of ice model level to 31. The output fields are less now. You can find some output files in

/lustre/f1/Benjei.Tsuang/tikal/runs/c192_rkmp_sit_m2_5d5d5d_v0.50/history/19800401