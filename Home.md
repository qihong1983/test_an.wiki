
[Link Title](page-slug)
# 接口文档



## 前端页面配置接口

### 请求地址url
- http://portal.netease.com/api/template_config

### 数据格式
- json

### 请求方式
- get/post

### 参数

| 当前页面id | 值 | 类型 | 字段说明 |
| :-----------: | :------: | :------------: | :-----------:  |
| page_id      | 1   | Number        | 页面的ID       | 
| page_type      | type   | String        |  | 
| user_id      | 11221   | Number       | 用户ID       | 
| user_group_id | 11 | Number        | 用户所在的组       | 


```json
{
	"page_id": 1,
	"page_type":"type",
	"user_id": 1,
	"user_group_id":1
}

```

### 响应

#### 接口结构

| 字段 | 值 | 说明 |
| :-----------: | :------: | :------: | 
| status   | true/false   |  数据反回状态 | 
| msg      | 成功/失败原因   | 后端反回的状态说明 | 
| data      | [{}]   | 对像数组 |

#### 布局 data.layout

| 字段 | 值 | 说明 |
| :-----------: | :------: | :------: | 
| layout_id   | 1   |  布局id | 
| sort_num      | 1   | 排序id | 
| column_num      | 2   | 列数 |

#### 布局 data.sub_layout

| 字段 | 值 | 说明 |
| :-----------: | :------: | :------: | 
| sub_layout_id   | 1   |  列id |
| layout_id   | 1   |  布局id |
 
#### 卡片 data.panel

| 字段 | 值 | 说明 |
| :-----------: | :------: | :------: | 
| panel_id   | 1   |  列id |
| layout_id   | 1   |  布局id |
| sub_layout_id | 1 | 列id
| is_tab | true/false | 是否是tab卡片 |
| chart_id | 1 | 当前图表id |
| chart_show_arr | [1,2,3] | 可用的图表列表 |
| height | 100 | 高度 |
| is_show_title | true/false | 是否显示标题 |
| is_show_indicator | true/false | 是否显示指标 |
| align_title | left/right | 卡片标题显示的位置 |
| data_total | 100| 列表条数 |
| data_source | new_user | 数据源 |
| x_axis_is_show | ||
| curr_x_axis
| x_axis_arr
| y_axis_is_show
| curr_y_axis
| y_axis_arr






```json
{
    //接口文档
    "status": true,
    "msg": "成功",
    "data": {
        "layout": [
            {
                "layout_id": 1,
                "sort_num": 1,
                "column_num": 1
            },
            {
                "layout_id": 2,
                "sort_num": 2,
                "column_num": 2
            },
            {
                "layout_id": 3,
                "sort_num": 3,
                "column_num": 3
            }
        ],
        "sub_layout": [
            {
                "sub_layout_id": 1,
                "layout_id": 1
            },
            {
                "sub_layout_id": 2,
                "layout_id": 2
            },
            {
                "sub_layout_id": 3,
                "layout_id": 2
            },
            {
                "sub_layout_id": 4,
                "layout_id": 3
            },
            {
                "sub_layout_id": 5,
                "layout_id": 3
            },
            {
                "sub_layout_id": 6,
                "layout_id": 3
            }
        ],
        "panel": [
            {
                "panel_id": 1,
                "layout_id": 1,
                "sub_layout_id": 1,
                "is_tab": true,
                "chart_id": 1,
                "chart_show_arr": [
                    1,
                    2
                ],
                "height": 100,
                "is_show_title": true,
                "is_show_indicator": true,
                "align_title": 0,
                "data_total": 100,
                "data_source": 0,
                "x_axis_is_show": true,
                "curr_x_axis": 1,
                "x_axis_arr": [
                    1,
                    2
                ],
                "y_axis_is_show": true,
                "curr_y_axis": 1,
                "y_axis_arr": [
                    1,
                    2
                ],
            },
            {
                "panel_id": 2,
                "layout_id": 2,
                "sub_layout_id": 1,
                "is_tab": true,
                "chart_id": 1,
                "chart_show_arr": [
                    1,
                    2
                ],
                "height": 100,
                "is_show_title": true,
                "is_show_indicator": true,
                "align_title": 0,
                "data_total": 100,
                "data_source": 0
            },
            {
                "panel_id": 3,
                "layout_id": 2,
                "sub_layout_id": 2,
                "is_tab": false,
                "chart_id": 1,
                "chart_show_arr": [
                    1,
                    2
                ],
                "height": 100,
                "is_show_title": true,
                "is_show_indicator": true,
                "align_title": 0,
                "data_total": 100,
                "data_source": 0
            },
            {
                "panel_id": 4,
                "layout_id": 2,
                "sub_layout_id": 2,
                "is_tab": false,
                "chart_id": 1,
                "chart_show_arr": [
                    1,
                    2
                ],
                "height": 100,
                "is_show_title": true,
                "is_show_indicator": true,
                "align_title": 0,
                "data_total": 100,
                "data_source": 0
            }
        ],
        "tab": [
            {
                "tab_id": 1,
                "tab_title": "TAB1",
                "panel_id": 1,
                "layout_id": 1,
                "sub_layout_id": 1
            },
            {
                "tab_id": 2,
                "tab_title": "TAB2",
                "panel_id": 1,
                "layout_id": 1,
                "sub_layout_id": 1
            }
        ],
        "chart_type": [
            {
                "chart_id": 1,
                "chart_title": "图表"
            },
            {
                "chart_id": 2,
                "chart_title": "柱状图"
            },
            {
                "chart_id": 3,
                "chart_title": "饼状图"
            },
            {
                "chart_id": 4,
                "chart_title": "曲线图"
            }
        ],
        "x_axis": [
            {
                "x_axis_id": 1,
                "x_axis_name": "日期"
            },
            {
                "x_axis_id": 2,
                "x_axis_name": "日期2"
            }
        ],
        "y_axis": [
            {
                "y_axis_id": 1,
                "y_axis_name": "日活"
            },
            {
                "y_axis_id": 2,
                "y_axis_name": "新增"
            }
        ]
    }
}

```