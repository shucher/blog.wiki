action:
{
  type: '[35] 获取议题大屏背景图片数据处理',
  payload: {
    message: '查询成功',
    status: '200',
    data: {
      id: '201901100020',
      createDate: 1547112730000,
      creator: 'WX111111',
      lastUpdateDate: 1555484121111,
      versionStamp: 0,
      meetingName: 'test111',
      timeZone: '8',
      startDate: 1547049600000,
      startDateStr: '2019.01.10',
      endDateStr: '2019.01.10',
      endDate: 1547049600000,
      lastUpdateBy: 'WX111111',
      creatorName: 'WX111111',
      isShowAttend: '1',
      remarks: '--'
    }
  }
}
state:
{
  root: {
    user: {
      id: 'WX111111',
      createDate: 1496804112000,
      creator: 'w3admin',
      lastUpdateDate: 1524276901000,
      lastUpdateUser: 'admin',
      versionStamp: 0,
      primitiveUserType: 0,
      userName: 'WX111111',
      userType: 'WX',
      isManager: 0,
      language: 'en',
      departmentCode: '028615',
      profileRole: ',W300002,|,W300006,',
      ownedDeptProfile: ',028655,|,022444,'
    },
    meetingId: '201901100020',
    readyCountDown: 0
  }
}

action:
{
  type: '[7] 议题列表数据处理',
  payload: [
    {
      id: 'ce2e76dd-5f76-43fb-becb-b32b4cdd4ae9',
      createDate: 1555483947000,
      creator: 'WX111111',
      lastUpdateDate: 1555484056000,
      lastUpdateUser: 'WX111111',
      versionStamp: 0,
      meetingId: '201901100020',
      topicContent: 'cloud meeting',
      fixedHeadcount: 4,
      passRule: 2,
      status: 2,
      isDisplayToScreen: 1,
      isVotePersionNum: 0,
      votedPersionNum: 0
    },
    {
      id: '43c3e3ba-50af-4f25-a31e-b1393fde0df1',
      createDate: 1555483986000,
      creator: 'WX222222',
      lastUpdateDate: 1555483986000,
      lastUpdateUser: 'WX222222',
      versionStamp: 0,
      meetingId: '201901100020',
      topicContent: 'smt ucd',
      fixedHeadcount: 12,
      passRule: 3,
      status: 1,
      isDisplayToScreen: 1,
      isVotePersionNum: 0,
      votedPersionNum: 0
    }
  ]
}
state: 
{
  root: {
    user: {
      id: 'WX111111',
      createDate: 1496804112000,
      creator: 'admin',
      lastUpdateDate: 1524276901000,
      lastUpdateUser: 'admin',
      versionStamp: 0,
      primitiveUserType: 0,
      userName: 'WX111111',
      userType: 'WX',
      isManager: 0,
      language: 'en',
      departmentCode: '028615',
      profileRole: ',W300002,|,W300006,',
      ownedDeptProfile: ',028615,|,022471,'
    },
    meetingId: '201901100020',
    readyCountDown: 0
  }
}

action:
{
  type: '[3] 更新用户信息',
  payload: {
    id: 'WX111111',
    createDate: 1496804112000,
    creator: 'admin',
    lastUpdateDate: 1524276901000,
    lastUpdateUser: 'admin',
    versionStamp: 0,
    primitiveUserType: 0,
    userName: 'WX111111',
    userType: 'WX',
    isManager: 0,
    language: 'en',
    departmentCode: '028615',
    profileRole: ',W300002,|,W300006,',
    ownedDeptProfile: ',028615,|,022471,'
  }
}
state:
{
  root: {
    user: {
      id: 'WX111111',
      createDate: 1496804112000,
      creator: 'admin',
      lastUpdateDate: 1524276901000,
      lastUpdateUser: 'admin',
      versionStamp: 0,
      primitiveUserType: 0,
      userName: '481490',
      userType: 'WX',
      isManager: 0,
      language: 'en',
      departmentCode: '028615',
      profileRole: ',W300002,|,W300006,',
      ownedDeptProfile: ',028615,|,022471,'
    },
    meetingId: '201901100020',
    readyCountDown: 0
  }
}

action:
{
  type: '[93] 3.2\t查询会议列表',
  payload: {
    countPerPage: 10,
    curpage: 1
  }
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[94] 更新会议列表',
  payload: {
    offset: 1,
    pageSize: 10,
    totalCount: 2,
    pageNum: 1,
    totalPage: 1,
    items: [
      {
        id: '201901100020',
        createDate: 1547112730000,
        createDateStr: '2019-01-10 17:32:10',
        creator: 'WX111111',
        lastUpdateDateStr: '2019-04-17 14:55:21',
        versionStamp: 0,
        meetingName: 'test111',
        timeZone: '8',
        startDate: 1547049600000,
        startDateStr: '2019.01.10',
        endDateStr: '2019.01.10',
        endDate: 1547049600000,
        lastUpdateBy: 'WX111111',
        creatorName: 'WX111111',
        isShowAttend: '1',
        remarks: '--'
      },
      {
        id: '201901030017',
        createDate: 1546508528000,
        createDateStr: '2019-01-03 17:42:08',
        creator: '00186895',
        lastUpdateDateStr: '2019-01-03 17:42:08',
        versionStamp: 0,
        meetingName: '0103演示',
        timeZone: '8',
        startDate: 1546444800000,
        startDateStr: '2019.01.03',
        endDateStr: '2019.01.31',
        endDate: 1548864000000,
        imagePath: '2yGGptGf.png',
        lastUpdateBy: '00186895',
        creatorName: '张三'
      }
    ]
  }
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[101] 重置会议信息表单'
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[97] 弹出会议详情'
}


点击创建后...
action:
{
  type: '[102] 3.1\t新增会议',
  payload: {
    id: '',
    meetingName: 'test112',
    timeZone: '8',
    startDateStr: '2019-04-20',
    endDateStr: '2019-04-20',
    remarks: 'hello world'
  }
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[98] 关闭会议详情'
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[93] 3.2\t查询会议列表',
  payload: {
    countPerPage: 10,
    curpage: 1
  }
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[94] 更新会议列表',
  payload: {
    offset: 1,
    pageSize: 10,
    totalCount: 4,
    pageNum: 1,
    totalPage: 1,
    items: [
      {
        id: '201904200040',
        createDate: 1555727025000,
        createDateStr: '2019-04-20 10:23:45',
        creator: 'WX1111',
        lastUpdateDateStr: '2019-04-20 10:23:45',
        versionStamp: 0,
        meetingName: 'test112',
        timeZone: '8',
        startDate: 1555689600000,
        startDateStr: '2019.04.20',
        endDateStr: '2019.04.20',
        endDate: 1555689600000,
        lastUpdateBy: 'WX111111',
        creatorName: 'WX111',
        isShowAttend: '2',
        remarks: 'hello world'
      },
      {
        id: '201901030017',
        createDate: 1546508528000,
        createDateStr: '2019-01-03 17:42:08',
        creator: '00111111',
        lastUpdateDateStr: '2019-01-03 17:42:08',
        versionStamp: 0,
        meetingName: '0103演示',
        timeZone: '8',
        startDate: 1546444800000,
        startDateStr: '2019.01.03',
        endDateStr: '2019.01.31',
        endDate: 1548864000000,
        imagePath: '2yGGptGf.png',
        lastUpdateBy: '00111111',
        creatorName: '张三'
      }
    ]
  }
}
state:
{
  root: {
    user: {},
    readyCountDown: 0
  }
}

action:
{
  type: '[5] 获取会议id议题id',
  payload: {
    meetingId: '201904200040'
  }
}
state:
{
  root: {
    user: {},
    meetingId: '201904200040',
    readyCountDown: 0
  }
}

action:
{
  type: '[55] 获取参会人员列表数据处理',
  payload: {
    message: '查询成功',
    total: 0,
    status: '200',
    data: {
      offset: 1,
      pageSize: 200,
      totalCount: 0,
      pageNum: 1,
      totalPage: 1,
      items: []
    },
    observer: 0,
    represent: 0
  }
}
state:
{
  root: {
    user: {},
    meetingId: '201904200040',
    readyCountDown: 0
  }
}

action:
{
  type: '[55] 获取参会人员列表数据处理',
  payload: {
    message: '查询成功',
    total: 1,
    status: '200',
    data: {
      offset: 1,
      pageSize: 200,
      totalCount: 1,
      pageNum: 1,
      totalPage: 1,
      items: [
        {
          id: '1a87768a-4a9a-462e-81b3-3a0006f5a871',
          createDate: 1555728160000,
          createDateStr: '2019-04-20 10:42',
          creator: 'WX111111',
          lastUpdateDate: 1555728160000,
          lastUpdateDateStr: '2019-04-20 10:42',
          versionStamp: 0,
          meetingId: '201904200040',
          empStaff: 'KF11111',
          persionOrder: 1,
          remarks: 'tag',
          lastUpdateBy: 'WX111111',
          empRole: 1,
          empName: 'WX',
          isVote: 0,
          isAttend: '1'
        }
      ]
    },
    observer: 0,
    represent: 1
  }
}
state:
{
  root: {
    user: {},
    meetingId: '201904200040',
    readyCountDown: 0
  }
}