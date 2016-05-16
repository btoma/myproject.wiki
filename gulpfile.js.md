Welcome to the myproject wiki!/**
 * Created by biven Toma on 1/19/16.
 */
var gulp = require('gulp');
var sass = require('gulp-sass');
var autoprefixer = require('gulp-autoprefixer');
var sourcemaps = require('gulp-sourcemaps');

gulp.task('sass', function(){
    return gulp.src('wp-content/themes/enfold-child/**/*.scss')
        .pipe(sourcemaps.init())
        .pipe(sass())
        .pipe(autoprefixer())
        .pipe(sourcemaps.write())
        .pipe(gulp.dest('wp-content/themes/enfold-child'))
});

gulp.task('watch', function(){
    gulp.watch('./**/*.scss', ['sass']);
});