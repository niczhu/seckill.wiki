```javascript

var tableInstance;
layui.use(['layer', 'table', 'form', 'laydate'], function () {

    var table = layui.table;
    var layer = layui.layer;
    var form = layui.form;
    var laydate = layui.laydate;

    laydate.render({
        elem: '#startTime' //指定元素
        , type: 'date'
    });

    laydate.render({
        elem: '#endTime' //指定元素
        , type: 'date'
    });

    var ids;

    // 列表
    tableInstance = table.render({
        elem: '#list',
        id: 'tableList',
        url: modelCode + '!list.action',
        // toolbar: '#tb',
        defaultToolbar: ['filter'],
        loading: true,
        where: {
            ui: 'layui'
        },
        page: true,
        limits: [10, 20, 50, 100, 300, 500, 1000],
        limit: 10
        , cols: [[
            // {type: 'checkbox', fixed: 'left'},
            {type: 'numbers', align: 'center', title: "序号"},
            {field: "totalPv", align: 'center', title: "浏览人数"},
            {field: "targetName", align: 'center', title: "政策名称"},
            {field: "op",  align: 'center', title: "操作", templet: '#op', width: 205},
            {field: "statType", hide:true, align: 'center', title: "类型"},
            {field: "targetId", hide:true, align: 'center', title: "targetId"},
            {field: "id", hide:true, align: 'center', title: "id"}
        ]],
        request: {
            pageName: 'pageCurrent', //页码的参数名称，默认：page
            limitName: 'pageSize' //每页数据量的参数名，默认：limit
        },
        parseData: function (res) { //res 即为原始返回的数据
            return {
                "code": 0, //解析接口状态
                "msg": res.message, //解析提示文本
                "count": res.totalProperty, //解析数据长度
                "data": res.rows //解析数据列表
            };
        }
    });

    //搜索框监听提交
    form.on('submit(search)', function (data) {
        tableInstance.reload({page: {start: 1}, where: data.field});
        return false;
    });

    //头工具栏事件
    table.on('toolbar(list)', function (obj) {
        let checkStatus = table.checkStatus(obj.config.id);
        let ids = "";
        var data = checkStatus.data;
        for (let i = 0; i < data.length; i++) {
            ids += data[i].id;
            if (i != data.length - 1) {
                ids += ",";
            }
        }
        // switch (obj.event) {
        //     // 批量删除
        //     case 'delete':
        //         if (ids.length == 0) {
        //             layer.msg("请选择要删除的数据");
        //             return false;
        //         }
        //         del(ids, menuId);
        //         break;
        // }

    });
});

// 删除
function del(ids, menuId) {
    layer.confirm('确定删除？', {icon: 3, title: '删除', offset: '35%'}, function (index) {
        $.ajax({
            type: "POST",
            url: modelCode + "!delete.action?ids=" + ids,
            data: {"ids": ids, "menuId": menuId},
            dataType: "json",
            success: function (data) {
                layer.msg(data.message, {time: 2000}, function () {
                    tableInstance.reload();
                    layer.close(index);
                });
            }
        });
    });
}








```