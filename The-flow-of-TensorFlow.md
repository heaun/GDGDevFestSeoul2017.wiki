* Speaker : 신정규

* Machine Learning 
- Start from 1940s...
- NMT : Neural machine translation 24hour to train on 32 GPUs.
- Experience - Task - Process : Task를 이루기위해 E를 하는 것. 
-type : supervise learning, unsupervised, reinforcement, recommender,,,

문제가 뭔지 인지 -> Train ML algoritm -> nogada... 
결론은 AI...
구현방법
- Neural Network가 제일 많이 사용..
1차) 70s 빅데이터를 사용할 컴퓨터가 없었음
2차) 90s 데이터가 없음
3차) 00s 이제 도래함. ㅋㅋ

cnn :이미지처리
rnn :
dqnetwork :로보트
2012s :딥러닝 상승

## TensorFlow
- 머신러닝 open source
- phthon api 
- gpu를 위한 nvidia 가능
- 만 2년이 안된 source.. 오픈소스중에 1위.. more than 24000 forks for last 12months..
- 6주마다 한번씩 release 됨..
- 상위버전에서 하위버전 프로그램이 안될 수도 있음. 

### library)
Caffe -> Theano -> Keras : 메타프레임워크 -> etc...

### type
- tenserflow serving : 웹서비스 할수있도록 docker와 함께 조인함..
- llvm compiler : byte code로 변환해주는 컴파일러..
- keras API Supports
- Eager Execution.. : interactive mode of tensorflow..

### how to use..
cpu : multi processor
gpu ; openAL
tpu : made by google...

## tensorflow code... 
not python use c++..., python은 환경설정 만드는 것..뿐.... 디버깅이 어렵다
java : tensorflow write가 들어가기 때문에 확장성 좋다. 

### Estimators : model이 tf인지 확인시켜주는 것. 
### Serving : rpc call하여 
### keras (https:keras.io)
- high level api
- "tf" prefix를 사용하면 tensorflow에서 사용됨. 
- language level만 호환되는 거임. 
### Dataset
- decoding and resizing image data
- 전처리해서-> 배열로 가지고 있음. 
### Eager execution 
- numpy-like 줄 단위로 디버깅 실행.. 
- python debugger tools.. printf로 볼 수 있음... 개발자 친화적으로 변해간다.

### Tenserflow Lite
- For using Mobile
- image recognition : send raw image vs. send detected label : Graph Freezing, Quantification, 
   16bit -> 8bit(int화)하여 분석하고 -> 16bit로 다시 리턴
 => Android Neural Network API..사ㅇㅇ..

### SUMMARY
- PRE-BAKED API..
- USER-SIDE DEEP LEARNING SERVICES.. 증대함..
- IOTs..
- Easy.. kERAS, pyTorch.. 
- SERVER-SIDE API..  ( ComputeCPP..-> OpenCL을 해보자로 되어있는 상황 )
- ADM에서 TensorFlow Lib 하고 있음.. github에 있음. 
- Realtime effect 
- Photos, video, voice recognition, privacy problem.. 

### Hand-held machine learning...
-Browser-side : XLA, WebGL, WebAssembly,,, shippe to every mainstream browser.. (just in this week..)

### Convertible NeuralNet Format
- ONNX : facebook, ms Caffe2, 규격 호환만듬. 
- Apple에서도 라이브러리 만듬... 



