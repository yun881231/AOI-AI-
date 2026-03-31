# 利用AOI及AI準確檢測出半導體晶片缺陷
本專案利用Python、OpenCV、Halcon、C#開發定位檢測演算法，製作一套演算法讓設備機器可以自動檢測出半導體晶片有無缺陷，以及缺陷位置和缺陷分類等，也利用Anomaly Detection、ResNet50等深度學習AI技術，提升預測缺陷位置與缺陷分類的準確性。
<p align="center">
  <img src="https://github.com/user-attachments/assets/28fe9b50-fc19-4030-aa27-2fc799ffd4db" width="45%" , height="400"/>
  <img src="https://github.com/user-attachments/assets/5c806870-5f54-4bcb-8a94-95c2b765afe6" width="45%" , height="400"/>
</p>

## AOI如何建模
1. 定位及裁檢測區塊
    ```c
   create_generic_shape_model (oShapeModel)
   ```

2. 利用其中一塊半導體Die的輪廓去對位找出其他Dies的輪廓，計算找出多少個Dies並將它裁切做AOI教導\
    ```c
   find_generic_shape_model (ImageZoomed, oShapeModel, MatchResultID, Matches)
   ```

3. 將裁出的Dies用AOI教導
   ```c
   create_variation_model (Width[0], Height[0], 'byte', 'standard', VariationModelID)
   ```
4. 查看AOI檢測結果
<p align="center">
   <img src="https://github.com/user-attachments/assets/0819fa16-71c1-4f28-b5be-287b10d6db2a" width="45%" , height="400"/>
</p>
   
   會發現雖然有正確的抓出實際缺陷，但有許多的Overkill誤判，因此會先使用面積濾掉一些小面積的Overkill，至於其他Overkill則用AI的方式濾掉。
   
## 使用AI的Anomaly Detection濾掉一部分的Overkill
1. 準備正樣本資料
   Anomaly Detection訓練的資料為正樣本，意思是若未訓練的資料則會判斷成負樣本，我們其實只要準備夠多的正樣本給AI訓練，再跟AOI判的結果取交集，就可以達到濾Overkill的效果，也因為正樣本相對好收集，因此Anomaly Detection的優點就是快速。
2. 將樣本切成六等份，進行AI訓練，增加檢出準確率
<p align="center">
   <img src="https://github.com/user-attachments/assets/89f47dff-9c50-448b-bb0d-236caa2ca417 "width="45%" , height="400"/)
</p>

4. 將AOI檢出的輪廓與AI預測的輪廓取交集，濾掉一部分的Overkill
5. 查看Anomaly Detection結果
<p align="center">
  <img src="https://github.com/user-attachments/assets/5c806870-5f54-4bcb-8a94-95c2b765afe6" width="45%" , height="400"/>
</p>

## 使用AI的Resnet50來準確預測每個Dies的類別，以及濾掉另一部份的Overkill
1. 準備正樣本、缺陷類別(凹陷、刮傷、髒污)各500個資料
2. 將各個類別資料切成六等份進行AI訓練
   ```c
   train_dl_model (DLDataset, DLModelHandle, TrainParam, 0, TrainResults, TrainInfos, EvaluationInfos)
   ```
4. 將AI預測的Label，判斷ok標籤的等份則將Region改為空值，以及Label改為AI預測的標籤。








   
