## 接口
### /CityQuery/listRegionByCity

## 请求参数
| 参数 | 类型 | 是否必传 | 备注 |
| ------ | ------ | ------ | ------ |
| cityName| String | 是 | 城市名 |

## 请求示例
>
>### Request Method: POST
>### Content-Type: application/json;charset=UTF-8
>### RequestPayload:
>### {
>###   "cityName": "上海"
>### }
> 
## 返回示例
>### {"responseCode":"1","responseMessage":"成功","data":["黄浦区","静安区","青浦区","闸北区","闵行区","长宁区","金山区","虹口>区","浦东新区","松江区","杨浦区","普陀区","徐汇区","崇明区","宝山区","奉贤区","嘉定区","上海周边","静安","闵行","青浦","崇明","松>江","闸北","长宁","奉贤","黄浦","杨浦","金山","卢湾","虹口","南汇","浦东","嘉定","徐汇","普陀","宝山"]}

## 返回说明
| 参数 | 类型 | 备注 |
| ------ | ------ | ------ |
| data| String[] | 区域名称 |
|responseCode | String | |
|responseCode | String | |


