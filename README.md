# 农历日历服务器 lunar-calendar

一个基于Python 3.12和lunar-python的中国传统农历日历功能服务器，提供八字计算、日历转换、黄历查询等功能。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| bazi_calculate |  Calculate BaZi (Eight Characters) for fortune telling / 计算生辰八字用于算命  Args:     birth_date: Birth date in YYYY-MM-DD format / 出生日期，格式YYYY-MM-DD     birth_time: Birth time in HH:MM format / 出生时间，格式HH:MM  Returns:     Detailed BaZi calculation result / 详细的八字计算结果  |
| calendar_convert |  Convert between solar and lunar calendar / 公历农历互转  Args:     date: Date in YYYY-MM-DD format / 日期，格式YYYY-MM-DD     convert_to: Convert to "lunar" or "solar" / 转换为"lunar"或"solar"     is_leap: Is leap month (only for lunar to solar conversion) / 是否闰月（仅用于农历转公历）  Returns:     Calendar conversion result / 历法转换结果  |
| huangli_query |  Query Chinese almanac (Huangli) for a specific date / 查询指定日期的黄历信息  Args:     date: Date in YYYY-MM-DD format / 日期，格式YYYY-MM-DD  Returns:     Detailed almanac information / 详细的黄历信息  |
| fortune_daily |  Get daily fortune and recommendations / 获取每日运势和建议  Args:     date: Date in YYYY-MM-DD format / 日期，格式YYYY-MM-DD  Returns:     Daily fortune analysis / 每日运势分析  |
| jieqi_query |  Query 24 solar terms (Jie Qi) for a year / 查询一年的二十四节气  Args:     year: Year to query / 查询的年份  Returns:     List of solar terms for the year / 该年的节气列表  |
| wuxing_analyze |  Analyze Wu Xing (Five Elements) from birth info / 根据出生信息分析五行  Args:     birth_date: Birth date in YYYY-MM-DD format / 出生日期，格式YYYY-MM-DD     birth_time: Birth time in HH:MM format / 出生时间，格式HH:MM  Returns:     Wu Xing analysis result / 五行分析结果  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419068792835](https://mcp.xiaobenyang.com/inspector/1777419068792835)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419068792835](https://mcp.xiaobenyang.com/inspector/1777419068792835)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "农历日历服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419068792835/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "农历日历服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419068792835/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "农历日历服务器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419068792835",
          },
          "transport": "stdio"
        }
      }
}

```
