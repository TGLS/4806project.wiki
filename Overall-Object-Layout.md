Right. So LearningObjectives belong to Courses and Categories. Courses may belong to many Programs, but within specific Academic Years (first, fourth, etc.) in these programs, as well as varying calendar year by calendar year (i.e. 2015-2016). Programs may differ on a calendar yearly basis as well.

So we could have for example:

* Software Engineering 1996-1997
  * Third Year
    * Programming Languages A
      * Understands the purpose of Super Classes
* Software Engineering 2016-2017
  * Third Year
    * Programming Languages B
      * Understands the purpose of higher order functions
* Software Engineering 2017-2018
  * Second Year
    * Programming Languages B
      * Understands the purpose of higher order functions

All these relations should be many-to-many (except one), because:
* Courses can share the same learning objectives (as one course may be an omnibus version of another, or may be a reduced version of another, or because we added a new objective in this year, or whatever), while having more than one objective of their own.
* Categories can obviously have more than one learning objective, and learning objectives may straddle boundaries of categories.
* Academic years have more than one course, and courses may belong to different academic years.
*  Programs and Courses may be unchanged between calendar years (thus remaining the same over years), and universities offer more than one program/course per calendar year.

The one not many-to-many relation is academic years to programs. While programs may have multiple academic years, there is no reason for there to reuse academic years between programs.