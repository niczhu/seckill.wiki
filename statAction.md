```java
package com.ucap.jycypolicy.action;

import com.ucap.common.util.PageBean;
import com.ucap.jycypolicy.domain.DashboardVo;
import com.ucap.jycypolicy.service.CyjyStatService;
import lombok.Getter;
import lombok.Setter;
import org.apache.struts2.convention.annotation.Action;
import org.apache.struts2.convention.annotation.ParentPackage;
import org.apache.struts2.convention.annotation.Result;
import org.apache.struts2.convention.annotation.Results;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Controller;

@Getter
@Setter
@Controller
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
@ParentPackage(value = "haslogin")
@Action(value = "jycyStat")
@Results(value = {
        @Result(name = "list", location = "/WEB-INF/jsp/jycypolicy/stat/stat_list.jsp")
})
public class StatAction extends PolicyBaseAction {
    private String MODEL_CODE = "jycyStat";
    private String DESC_MODEL = "浏览统计";
    private DashboardVo dashboardData;
    @Autowired
    private CyjyStatService statService;

    public String toList() {
        this.logPrintRequest();
        page = new PageBean();
        // todo: remove
        statService.incrementPolicyPv(9L);
        statService.incrementPolicyPv(5L);
        statService.incrementSitPv();
        statService.statDashboard();

        // 处理按钮权限
        processRight();
        setParamToRequest("modelCode", MODEL_CODE);
        return LIST;
    }


    // 列表页返回json数据
    public String list() throws Exception {
        this.logPrintRequest();
        String statType = getParamFromRequest("stat_type");
        String startTime = getParamFromRequest("startTime");
        String endTime = getParamFromRequest("endTime");
        String pageCurrent = getParamFromRequest("pageCurrent", "1");
        String pageSize = getParamFromRequest("pageSize", "10");
        String filed = "id,pv,uv,stat_type,target_id,desc,stat_date,createdBy,createdTime,modifiedBy,modifiedTime,deleteFlag";
        page = this.statService.page(statType, startTime, endTime, pageCurrent, pageSize);
        getResponse().getWriter().write(page4JsonArray(filed));
        return NONE;
    }

    public String dashboardJson() {
        this.logPrintRequest();
        dashboardData = statService.statDashboard();
        log.info("dashboardJson =>" + dashboardData);
        return NONE;
    }

}






```