
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>echarts</title>
</head>
<body>
   //创建容器
    <div id="main"style="width:600px;height: 400px;"></div>
//引入echarts文件
    <script src="echarts.common.min.js"></script>
    <script type="text/javascript">
      //初始化echarts的实例
        var myChart = echarts.init(document.getElementById('main'));
     //指定图表配置项和数据
        var option = {
            title:{
                text:'年度销量'
            },
            tooltipp:{},
            legend:{
                data:['销量']
            },
            xAxis:{
                data:['衬衫','羊毛衫','雪纺衫','裤子','高跟鞋','袜子']
            },
            yAxis:{},
            series:[{
                name:'销量',
                type:'bar',
                data:[5,25,36,10,10,20]

            }]

        };
       //使用刚指定的配置项和数据显示图表。
        myChart.setOption(option);
    </script>
</body>
</html>