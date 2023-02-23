### Demo train & test

```bash
python ./train_network.py ../demo/03001627/ ./outTrainDemo10epochs --use_sq --lr 1e-4 --n_primitives 20 --train_with_bernoulli --dataset_type shapenet_v2 --use_chamfer --run_on_gpu --epochs 10

python ./forward_pass.py ../demo/03001627/ outPredDemo10epochs/ --model_tag "dac4af24e2facd7d3000ca4b04fcd6ac" --n_primitives 20 --weight_file outTrainDemo10epochs/OAV9Y36KN/model_1 --train_with_bernoulli --use_sq --dataset_type shapenet_v2  --save_prediction_as_mesh
```